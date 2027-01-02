# CI and dependency maintenance

Notes for maintaining `.github/`: the Dependabot config and the workflows.
They live here, not as comments in those files, because editing those files
has side effects. Any change to `dependabot.yml` on main makes Dependabot
re-check every ecosystem, and a workflow edit re-runs that workflow on merge,
image builds and chart publish included. Comments in those files explain the
lines next to them; learnings and procedures go here.

## Dependabot: settings outside `dependabot.yml`

Repo-settings toggles, verified 2026-09-06:

- **Dependabot alerts: on.** They are the signal for transitive CVEs, which
  version updates never fix (Dependabot can't refresh in-range transitives
  for npm — a version-bump PR never drags a fix along). An alert = likely
  manual `npm update <transitive>` (see PR #19, #30).
  - An alert can show up at any time: seconds after a merge that changed a
    lockfile, or days after the advisory with no merge in between. "0 open"
    is therefore no statement about the lockfile; `npm audit` in `frontend/`
    is, and it also lists what has no alert yet.
  - When the flagged package is pinned exactly by its parent, `npm update
    <package>` changes nothing. Look for a newer in-range version of the
    parent that moved the pin, and update that (`npm update <parent>
    --package-lock-only`; 2027-01-02: `js-yaml` through
    `@redocly/openapi-core`).
  - If no fixed version fits every parent's range, `npm update` can't help
    (2026-11-07: the minimatch fix exists only in 11.x, while all parents
    pin 10.x), and an `overrides` entry would force an untested major on
    them. That alone doesn't make the alert tolerable: first assess how the
    vulnerable code is reached here, and with whose input. If the risk is
    acceptable, dismiss as "tolerable risk" with the re-check trigger in the
    comment (GitHub limits its length); Dependabot alerts 4 and 27 went that
    way. If not, the remaining options are an override tested on its own,
    replacing the parent, or dropping the dependency.
  - GitHub auto-dismisses some dev-scope alerts, HIGH ones included, and the
    web UI hides them; `gh api repos/<owner>/<repo>/dependabot/alerts` lists
    them.
- **Dependabot security-update PRs: off, on purpose.** They ignore cooldown
  and bump straight to latest, i.e. they systematically break the 3-day
  guard even when no bump to latest is needed. Keep them off.
- **Docker base images never get alerts** (not in the dependency graph).
  The two runtime bases and the backend's build base (the JDK) are pinned
  by digest since 2026-11-15 (ADR-0010), the frontend's build base (node)
  since 2026-12-11, so their updates come as version-update PRs instead, on
  the Friday run.
  For a critical nginx/temurin advisory don't wait for that — bump by hand:
  the new tag, and the index digest from `docker buildx imagetools inspect
  <image>:<tag>` (top-level "Digest:").

## Review traps for bump PRs

- **Docker bumps + action bumps inside build-and-push:** PR CI runs the
  verify jobs only — images are built AFTER merge to main, so a broken
  base-image or buildx bump merges green. Pre-merge proof: push the PR head
  to `build-image/<name>`, then `gh workflow run backend.yml --ref
  build-image/<name>` (+ `frontend.yml`). Always dispatch: it is the one
  trigger in those workflows without a `paths:` filter.
- **A runtime base-image bump is the one bump whose image is worth
  deploying for its own sake.** npm dev-dependency rounds mostly change what
  CI runs, not what is served; a new nginx or JRE changes what runs in the
  cluster. The merge builds exactly one image, backend or frontend, and
  its base is the only difference that matters: the build images are
  pinned too (node since 2026-12-11; until then it floated as
  `node:26-alpine`, and the same build could pick up a newer node), and
  Maven comes from the wrapper. (The backend build stage's `unzip` comes
  unpinned from the Ubuntu archive; it only unpacks Maven.) A bump of a
  build image alone — the JDK line, node — changes what builds the jar or
  the bundle, not what runs.
- **Pinned base images: a digest-move PR says nothing about what moved.**
  Its title names two short digests and no version ("Bump eclipse-temurin
  from `0a3f329` to `db5cc63`"), also for nginx when the same tag was
  rebuilt. First seen 2026-11-20 (PR #82, PR #83), in the week of a Java
  and an nginx security release — and neither PR carried the fix:
  - The Temurin PR moved both `FROM` lines of `backend/Dockerfile`
    (`21-jdk` and `21-jre`, each to its own digest) in one PR titled after
    the `21-jdk` digests. All Linux manifests in the old and new index were
    identical; only the `windows/amd64` entries had been rebuilt. An index
    digest moves when any platform in it does.
  - The nginx PR was a rebuild of the same `1.30.6` tag. The fixed
    `1.30.7` image was two days old and did not get proposed: the cooldown
    (3 days then) held the new tag back, and Dependabot fell back to the
    tag it could propose. The same on 2026-12-11 with `1.30.9` (PR #94).
    How the cooldown counts: "Docker cooldown" below.
  - The fixed Temurin build reached the tag platform by platform within
    hours (amd64 first; the index digest changed twice in one evening
    while arm64 still was the old manifest). A pin taken during such a
    rollout is followed by another digest PR.

  So for every such PR, look at what the digests are:
  - `docker buildx imagetools inspect <image>@<digest> --format '{{json
    .}}'` shows each platform's image config without pulling:
    `JAVA_VERSION` / `NGINX_VERSION` in `.image["linux/arm64"].config.Env`,
    and `created`.
  - `docker buildx imagetools inspect --raw <image>@<digest>` lists the
    per-platform manifest digests; compare old and new to see which
    platforms changed at all.
  - These calls count against Docker Hub's anonymous pull limit (a 429
    after a few dozen). `https://hub.docker.com/v2/repositories/<repo>/tags/<tag>`
    (`library/eclipse-temurin` for the official image) answers the same
    for a tag: index digest, per-platform digests and push times.

  If the PR is not the update that is wanted, bump by hand (see "Docker
  base images never get alerts" above) and let Dependabot close its PR.
  A PR that changes the tag's shape or drops part of its suffix (`-jre`,
  `-resolute`, `-alpine-slim`): close it and bump by hand. In
  `backend/Dockerfile` only the `-jre-` line changes what runs.
- **A Maven wrapper bump is two lines, and Dependabot's version of it is
  not mergeable as is: it also rewrites `mvnw.cmd`.**
  `backend/.mvn/wrapper/maven-wrapper.properties`
  carries `distributionSha256Sum` next to `distributionUrl` (since
  2026-11-15): `./mvnw` refuses a Maven download that does not match — in
  CI's verify job, on a developer machine, and in the backend image build,
  which uses the wrapper too. To bump by hand:
  - Maven Central publishes a `.sha512` for the zip, no `.sha256`. Download
    the zip, compare `shasum -a 512` with the published `.sha512` (the same
    file is on `downloads.apache.org/maven/`, a second host to compare
    with), then put `shasum -a 256` into the properties file.
  - `MAVEN_USER_HOME=$(mktemp -d) ./mvnw -v` proves it: a fresh download,
    validated. A wrong hash ends in "Failed to validate Maven distribution
    SHA-256".
  - The same message with a correct hash means `unzip` is missing: the
    wrapper script then downloads the `.tar.gz` instead of the `.zip`, and
    the hash is the zip's. That is why `backend/Dockerfile` installs unzip
    in its build stage.
  - Dependabot's own bump rewrites `mvnw.cmd` with CRLF line endings in
    the committed file, every time so far (PR #51, PR #78, PR #88). The
    content is otherwise the same, but `backend/.gitattributes` (`*.cmd
    text eol=crlf`) then shows the file as modified forever (repaired once
    in PR #54). The PR is green all the same, so read the diff: 189 changed
    lines in `mvnw.cmd` that `git diff --ignore-cr-at-eol` reduces to none.
  - With the hash line in place (PR #88, 2026-11-27, Maven 3.10.1 →
    3.10.2) Dependabot changed the URL and the hash together, and the hash
    was right. One data point: still check it as above, and still read the
    diff for a dropped line (the PR would be green and the check gone).
  - Repair on the Dependabot branch instead of redoing the bump: `git
    checkout origin/main -- backend/mvnw.cmd`, commit, push. The squash
    merge then touches only the properties file (and whatever else the
    group bumped). Don't comment `@dependabot rebase` or `recreate`
    afterwards: it would drop the commit. PR CI does not build the image,
    and the image build downloads Maven through the wrapper too, so add
    the `build-image/` pretest from the first trap.
- **Maven cooldown counts from the upload to Maven Central, not from the
  release.** Dependabot takes the `Last-Modified` of the version's `.pom`
  (a `HEAD` request in the job log). Apache projects upload, vote for
  about three days, and only then release, so such a version passes the
  3-day cooldown at the moment it becomes public: the Maven wrapper 3.4.1
  was proposed 2027-01-01 (PR #111) 2.5 hours after its release, with files
  dated 12-29. For an `org.apache.*` bump compare with the release date
  (the project's GitHub release, or `<lastUpdated>` in the artifact's
  `maven-metadata.xml`) and leave it out of the round if it is younger
  than three days.
- **springdoc majors track Spring Boot majors** — a springdoc major PR only
  makes sense together with the matching Boot line.
- **Boot minors/majors can relocate classes/packages** (seen live: 4.1 moved
  `TestRestTemplate`). `./mvnw verify` in PR CI catches it at compile time;
  expect occasional import-fix commits on top of Boot bump PRs.
- **Lockstep packages vs. cooldown:** cooldown applies per dependency, so a
  pair that must move together gets split when its halves publish hours
  apart. Seen 2026-10-30: `eslint-plugin-oxlint` peer-pins `oxlint` to its
  own minor and publishes 0–18 h after it; the weekly run found oxlint
  1.90.0 past the 3 days and the plugin 37 min short, so the group PR bumped
  oxlint alone and `npm ci` failed with ERESOLVE (PR #65). Dependabot opens
  such a PR anyway: it writes the lockfile with `npm install --force` (seen
  in its job log, 2026-11-07). Exempting the plugin from cooldown doesn't
  help: it could then run ahead of oxlint.
  Fix: first check that the matching plugin version exists (`npm view
  eslint-plugin-oxlint versions`); the plugin sometimes skips one.
  - It exists but is younger than 3 days: once it clears cooldown, comment
    `@dependabot recreate`. On PR #65 that closed the PR and opened a
    complete one (PR #66).
  - It doesn't exist (2026-11-06: the plugin went 1.90.0 → 1.92.0, PR #68):
    recreate can't help. Push `npm install -D oxlint@~<main's minor>` onto
    the Dependabot branch, merge the rest, and let a later weekly run bump
    the pair. After such a push, don't comment `@dependabot rebase` or
    `recreate` on that PR: it would drop the commit.

## Docker cooldown: what it counts, and how a pin starves

Read from Dependabot's source (`dependabot-core`,
`docker/lib/dependabot/docker/update_checker.rb`) on 2026-12-11 and matched
against the job logs of three Friday runs. It is behaviour of a tool that
changes; when a PR is missing, read the log again (below) before trusting
this section.

- **The clock is the tag's last push** on Docker Hub (`tag_last_pushed`),
  not the image's build date and not the software's release date. Every
  re-push of a tag restarts it, whatever the push changed.
- **A newer tag inside the cooldown is skipped, and the next older tag is
  tried.** That is the only fallback: to an older tag, never to an older
  digest of the same tag. A registry keeps one digest per tag.
- **A digest-only move** (same tag, rebuilt) is held back by the same clock
  on that one tag. If the tag is pushed again before the cooldown is over,
  the earlier build is never proposed.
- **So a pin starves when its tag is pushed more often than cooldown plus
  the time to the next run allow**, or regularly in the days before the
  run. Seen with `eclipse-temurin:21-jre`: the tag got a fixed arm64 JRE on
  2026-12-02, was pushed again within three days before the runs of 12-04
  and 12-11 (the second time only its Windows images had changed), and both
  runs skipped it. The pin stayed at the build of 11-20.
- **Nothing reports this.** No PR, no alert; the run is green. The only
  trace is a line in the job log: `gh run list` shows the runs ("docker in
  /backend, /frontend - Update #…"), and `gh run view <id> --log | grep -E
  "Skipping tag|Latest version is|No update needed"` the decisions.
  "Skipping tag <the pinned tag> due to cooldown period" two runs in a row
  is a starving pin: bump by hand.
- **A closed digest PR can stand in the way of the next one for the same
  tag.** Seen 2027-01-01: the nginx tag had been rebuilt, and the run logged
  "Pull request #100 already exists for nginx/nginx-unprivileged with
  latest version 1.30.9-alpine-slim" about a PR closed ten days earlier,
  and proposed nothing. Add `already exists` to the grep above; when it
  names a closed PR, compare the pinned digest with `docker buildx
  imagetools inspect <image>:<tag>` and bump by hand.

What the config does about it (2026-12-11):

- **Full version tags everywhere.** A more specific tag is pushed less
  often than a channel tag, and there are older ones to fall back to
  (`1.30.8` while `1.30.9` cools down). The pin also says which version
  runs, so a PR title names versions and "is this current" is a look at the
  registry's tag list. It does not make starving visible, and it does not
  rule it out: a version tag is rebuilt and pushed again too, as long as it
  is the newest of its line. That the tags chosen here would not have
  starved in the weeks looked at is an observation about those weeks.
- **`-resolute` for Temurin.** `21-jre` and `21.0.13.1_2-jre` are the same
  index, Windows images included, pushed in the same minute.
  `21.0.13.1_2-jre-resolute` is the Linux-only index with the same Linux
  images, and was last pushed nine days before the run that skipped the
  other two. The price is that the Ubuntu release is part of the pin:
  - Dependabot never proposes another suffix. Moving to the next Ubuntu
    release is done by hand, on both `FROM` lines of `backend/Dockerfile`
    in one change.
  - When the image's maintainers stop building for an Ubuntu release, its
    tags stop moving — which looks exactly like "nothing new". Ubuntu
    26.04 ("resolute") is an LTS, supported into 2031, but the images may
    move on earlier. Check when the next LTS (28.04) appears among the
    tags, and whenever a new Java patch release is announced without a
    PR following within two runs.
  - The Java version in the tag is compound (`21.0.13.1_2`: version, then
    build after the underscore; an out-of-band release has one number
    more). Dependabot's source handles both forms; a PR for it has not
    been seen yet. The first one is due with the next quarterly Java
    release — if that run proposes nothing, bump by hand and note it here.
- **`default-days: 1` for docker.** Whole days are the only unit. nginx
  stable and node have published security releases on Wednesday evening
  UTC (nginx 1.30.7 on 2026-11-18 17:37, 1.30.9 on 12-09 17:52; node
  26.15.0 on 12-09 20:05); the Friday run at 18:03 UTC finds them two days
  and some minutes old. Three days misses them every time, two is decided
  by minutes. One day still holds back anything pushed since Thursday
  evening, for one week if the tag then rests. The reasoning for accepting
  one day: these are images with many users, where a bad push is noticed
  within hours, and they are pinned by digest, so nothing arrives outside
  a PR that gets read.

## Merging several bump PRs in one round

Each merge to main builds only what its paths touch, so the order of the
merges decides which image tags the round ends with.

- **A PR that touches both `backend.yml` and `frontend.yml` goes last.** Its
  merge builds both images from the final tree, so both deploy candidates
  carry the same `sha-` tag. Done 2026-11-13: a `docker/login-action` bump
  (PR #71) went in after the four other PRs of that round. In a round
  without such a PR, the candidates are the last merge that built the
  backend image and the last one that built the frontend image.
- **Two npm PRs in one round** (the minor/patch group plus a major, which
  arrives on its own): Dependabot wrote both lockfiles against the same
  main. After merging the first, comment `@dependabot rebase` on the second.
  Dependabot then writes that lockfile again on the new main, and PR CI runs
  on the combination that will land. Seen 2026-11-13 (PR #74, then PR #75):
  GitHub showed PR #75 as mergeable without the rebase; the rebased branch
  was there about 2.5 minutes after the comment, with the same package
  changes as before.
  - The rebase writes a new lockfile and changes the head SHA. Compare its
    package changes with the ones already reviewed before merging.
  - Not on a PR that carries a pushed commit: see the lockstep trap above.

## TypeScript 7

`dependabot.yml` ignores `typescript` 7.x (the whole major since
2027-01-02, `7.0.x` before). Two tools here run on the TypeScript 6
JavaScript API, which TS 7 (the native port) does not have:

- `typescript-eslint` 8 stops the lint step with "typescript-eslint does
  not support TS 7.0" (PR #110, TS 7.1.2, closed unmerged).
- `vue-tsc` 3 will not get TS 7 support. Its successor is
  `@vue/content-mapper`, with which TS 7's own `tsc` checks `.vue` files
  (https://github.com/vuejs/language-tools/issues/5381, closing comments);
  it was an alpha on 2027-01-01.

`vite build` does not use `typescript`, so only lint and type-check notice.

Look again when both exist as stable releases: Vue language-tools 4.0
(`npm view @vue/content-mapper dist-tags`: a `latest` without `-alpha`)
and a `typescript-eslint` that
names TS 7 in its `typescript` peer range (`npm view typescript-eslint
peerDependencies`). Nothing in Dependabot announces that moment. The move
is then one PR: the `type-check` script, the dev dependencies, the TS 7
bump, and the ignore rule goes.

## Tool versions in workflow inputs

Dependabot bumps the actions (`uses:` lines), not the tool versions passed
to them as inputs: `node-version`, `java-version`, and the Helm `version` in
`chart.yml`. Those move by hand.

Helm is pinned (`v4.3.1` since 2026-11-15) because `azure/setup-helm`
otherwise installs the newest release at the minute the job runs — the chart
would be linted, packaged and published by a tool version nobody chose,
possibly hours old (v4.3.2 was two days old that day, inside the 3-day guard
the dependency bumps keep). To move it: pick a release at least three days
old (https://github.com/helm/helm/releases), change `HELM_VERSION` in
`chart.yml`, and expect the merge to republish the current chart version
under a new digest — the same effect as any other `chart.yml` edit.

## Runner images

Every job pins `runs-on: ubuntu-26.04` instead of `ubuntu-latest`, so moving
to a new runner image happens when we choose, not when GitHub migrates the
label. The move from 24.04 happened 2026-10-30, ahead of the `ubuntu-latest`
migration (rollout 2026-10-19 → 2026-11-19,
https://github.com/actions/runner-images/issues/14748), after a green
`build-image/` run on 26.04: both verify jobs and both image builds.
Dependabot doesn't bump these labels; GitHub announces image retirements in
that repository.

Moving to a new image:

1. On a branch, change every `runs-on:` in `.github/workflows/`. A local
   actionlint may not know a brand-new label yet (1.7.12 didn't know
   `ubuntu-26.04`); `actionlint -ignore 'label "<label>" is unknown'`.
2. Push it as `build-image/<name>`, then check which runs started. On
   2026-10-30 that push alone ran `backend.yml` and `frontend.yml` in full,
   verify AND build-and-push (the commit touched both files, which their
   `paths:` filters include). Dispatch (`gh workflow run backend.yml --ref
   build-image/<name>`) only what didn't start, or the images build twice.
   The PR alone runs only the verify jobs and the chart lint.
3. Don't dispatch `chart.yml` from a branch: its publish job runs on every
   non-PR event and would push the chart from that branch. Chart publish
   first runs on the new image after merge.
4. Each job's log names the image that actually ran under
   "Set up job → Runner Image".

Merging touches all three workflows, so it rebuilds both images (same
source, new `sha-` tags) and republishes the unchanged chart version (new
digest under the same tag). Consumers pinning the chart by digest see no
change.
