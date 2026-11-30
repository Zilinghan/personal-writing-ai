# APPFL in Planet 9: proposed design

| | |
| --- | --- |
| Prepared by | Argonne National Laboratory (Matthew Joel, Zilinghan Li) |
| For | St. Jude WG3 framework group |
| Context | Follow-up to the 19 Nov 2026 meeting |
| Status | Draft |

## Summary

- The St. Jude Planet 9 prototype follows the same pattern as an APPFL federation. Sites train locally and upload updates, then a coordinator merges them and publishes a new model version. The overall design does not need to change.
- **Step 1.** APPFL replaces `optic merge --patch` inside the existing merge job. The daemon, S3 layout, Batch job, `result.json` handoff and failure handling are unchanged.
- **Step 2.** A long-running APPFL server decides when to merge. This adds partial participation (merging once K sites have reported) and compute-aware scheduling (each site's work is sized to its training speed).
- In the browser, a JavaScript SDK handles all network traffic, and the Wasm module only does local computation.
- First test: the smallest MLP on synthetic data, benchmarked end to end, including the data copies between Wasm and JS.

## 1. Current merge pipeline

St. Jude's diagram, unchanged.

```mermaid
sequenceDiagram
  autonumber
  participant D as Daemon scheduler
  participant ST as Federation storage<br/>(S3 batches bucket)
  participant B as AWS Batch<br/>(region's job queue)
  participant C as Merge container<br/>(e.g. optic-native)
  participant R2 as Cloudflare R2<br/>(public base model)
  D->>ST: Write round.json
  D->>B: SubmitJob "federation-ID-round-N"<br/>job definition ENGINE--REGION<br/>env: manifest URI, result URI, region
  B-->>D: Batch job id (saved on the round)
  B->>C: Start container
  C->>ST: Read round.json, base patch, every update
  C->>R2: Download version 0 weights
  C->>C: Validate each update, optic merge --patch,<br/>strip diagnosis counts, rewrite patch vs version 0,<br/>optic apply to get the hash
  C->>ST: Write patch files, then result.json last
  loop every tick (60 s) while the round is merging
    D->>ST: Does result.json exist?
    alt yes
      D->>D: Leave loop, go to checks below
    else not yet
      D->>B: DescribeJobs: what is the job's status?
      alt still running, under 12 h
        D->>D: Do nothing, check again next tick
      else job FAILED
        D->>D: Round failed, federation paused
      else job SUCCEEDED but no result.json for 10 min
        D->>D: Round failed, federation paused
      else running over 12 h
        D->>D: Round failed (timed out), federation paused
      end
    end
  end
  D->>D: Parse result.json: files in output folder?<br/>enough sites accepted? automated checks pass?
  alt all pass
    D->>D: New training version, round = merged,<br/>delete the sites' update files
  else any fail
    D->>D: Round failed, federation paused
  end
```

## 2. Merge pipeline with APPFL (step 1)

Changed steps are shaded orange. All other steps are unchanged from section 1.

1. `round.json` gains an `appfl` section: the aggregator, its settings, and the minimum number of sites.
2. The Batch job uses an APPFL image (`ENGINE = appfl`).
3. The container also reads each update's metadata (sample count, local steps, training time), plus the previous round's APPFL state if there is one.
4. APPFL replaces `optic merge --patch`. The container loads each update as weights and calls `global_update(site, update, sample_count)` for each accepted site. The aggregator merges them (FedAvg initially), and the result is written back as an Optic patch.
5. APPFL state and metrics are written next to the patch files. `result.json` is still written last.
6. The daemon's "enough sites accepted?" check reads its minimum from the `appfl` section.

To roll back, set the engine back to `optic-native`.

```mermaid
sequenceDiagram
  autonumber
  participant D as Daemon scheduler
  participant ST as Federation storage<br/>(S3 batches bucket)
  participant B as AWS Batch<br/>(region's job queue)
  participant C as Merge container<br/>(APPFL server agent + optic CLI)
  participant R2 as Cloudflare R2<br/>(public base model)
  Note over D,R2: Orange steps are new or changed for APPFL. Everything else is the same as the original.
  rect rgba(255, 160, 0, 0.18)
    D->>ST: Write round.json, now with an "appfl" section<br/>(aggregator, aggregator settings, minimum sites)
  end
  rect rgba(255, 160, 0, 0.18)
    D->>B: SubmitJob "federation-ID-round-N"<br/>job definition ENGINE--REGION with ENGINE = appfl<br/>env: manifest URI, result URI, region
  end
  B-->>D: Batch job id (saved on the round)
  B->>C: Start container
  rect rgba(255, 160, 0, 0.18)
    C->>ST: Read round.json, base patch, every update,<br/>each update's metadata (sample count, local steps, train time),<br/>and last round's APPFL state if there is one
  end
  C->>R2: Download version 0 weights
  C->>C: Validate each update, strip diagnosis counts
  rect rgba(255, 160, 0, 0.18)
    Note right of C: APPFL replaces "optic merge --patch"
    C->>C: Load each update as weights<br/>(optic patch adapter, format to agree with St. Jude)
    C->>C: APPFL server agent: global_update(site, update, sample count)<br/>for every accepted site. The scheduler hands the set<br/>to the aggregator (FedAvg first, FedAdam or FedYogi later)
    C->>C: Write the merged weights back out as an optic patch
  end
  C->>C: Rewrite patch vs version 0,<br/>optic apply to get the hash
  rect rgba(255, 160, 0, 0.18)
    C->>ST: Write patch files, APPFL state and metrics,<br/>then result.json last
  end
  loop every tick (60 s) while the round is merging
    D->>ST: Does result.json exist?
    alt yes
      D->>D: Leave loop, go to checks below
    else not yet
      D->>B: DescribeJobs: what is the job's status?
      alt still running, under 12 h
        D->>D: Do nothing, check again next tick
      else job FAILED
        D->>D: Round failed, federation paused
      else job SUCCEEDED but no result.json for 10 min
        D->>D: Round failed, federation paused
      else running over 12 h
        D->>D: Round failed (timed out), federation paused
      end
    end
  end
  rect rgba(255, 160, 0, 0.18)
    D->>D: Parse result.json: files in output folder?<br/>enough sites accepted (minimum from the appfl section)?<br/>automated checks pass?
  end
  alt all pass
    D->>D: New training version, round = merged,<br/>delete the sites' update files
  else any fail
    D->>D: Round failed, federation paused
  end
```

## 3. Full round with the JS SDK

The diagrams in sections 1 and 2 start after the sites have uploaded. This diagram covers the full round and shows where the SDK sits.

```mermaid
sequenceDiagram
  autonumber
  actor A as FL admin<br/>(Planet 9 FL page)
  box transparent Site browser (one per site)
    participant W as Wasm module<br/>(pipeline, local training)
    participant J as JS SDK for APPFL<br/>(TypeScript, built by Argonne)
  end
  participant P as Planet 9 FL API<br/>(login, upload URLs, round status)
  participant ST as Federation storage<br/>(S3 batches bucket)
  participant D as Daemon scheduler
  A->>D: Start round N: pipeline, sites, round timer, APPFL settings
  D->>ST: Write round.json,<br/>version N is the current model
  loop Each selected site, whenever its browser is open
    J->>P: getConfiguration(federation, site)
    P-->>J: Round N settings: model version,<br/>local steps, batch size, learning rate
    J->>P: getGlobalModel(round N)
    P-->>J: Short-lived read URL for version N
    J->>ST: Download version N weights
    J->>W: Pass weights into Wasm<br/>(JS to Wasm copy, benchmark this)
    W->>W: Train on the site's selected files.<br/>Patient data never leaves the browser
    W-->>J: Local update and sample count<br/>(Wasm to JS copy, benchmark this)
    rect rgba(90, 120, 255, 0.10)
      Note over J,ST: updateGlobalModel() does these four steps
      J->>P: Ask for an upload URL for site and round N
      P-->>J: Short-lived upload URL<br/>scoped to this site and round
      J->>ST: Upload update and metadata<br/>(sample count, local steps, train time)
      J->>P: Mark this site's upload complete
    end
    P-->>J: Status: waiting for other sites
  end
  loop every tick (60 s) during round N
    D->>ST: Have all selected sites uploaded?<br/>Has the round timer run out?
  end
  D->>D: Merge round N with APPFL<br/>(see the merge pipeline diagram)
  D->>ST: Version N+1 becomes<br/>the current model
  loop Each site polls while its browser is open
    J->>P: getStatus(round N)
    P-->>J: Merged, version N+1 is ready
  end
  Note over W,D: Round N+1 starts from version N+1.<br/>Sites that don't join FL still run the pipeline offline and never call the SDK.
```

The proposed SDK calls are listed below. Their names follow APPFL's client calls, so the same SDK also works for step 2. They are a starting point for the SDK spec.

| SDK call | Purpose | APPFL equivalent |
| --- | --- | --- |
| `getConfiguration()` | Round settings: model version, local steps, batch size, learning rate | `GetConfiguration` |
| `getGlobalModel(round)` | Gets a short-lived URL and downloads the current weights | `GetGlobalModel` |
| `updateGlobalModel(update, meta)` | Gets an upload URL, uploads the update and metadata, and marks the site done | `UpdateGlobalModel` |
| `getStatus(round)` | Polls until the merged version is ready | Client-driven polling |
| `invokeCustomAction(name, data)` | Extras, such as a data readiness report or leaving the federation | `InvokeCustomAction` |

## 4. APPFL decides when to merge (step 2)

The SDK calls are the same as in step 1. The APPFL server writes `result.json` the same way the merge container does, so the daemon's watch loop and pause logic are unchanged.

```mermaid
sequenceDiagram
  autonumber
  participant J as Site browser<br/>(JS SDK for APPFL)
  participant P as Planet 9 FL API
  participant S as APPFL server<br/>(long-running, in St. Jude's AWS)
  participant ST as Federation storage<br/>(S3 batches bucket)
  participant D as Daemon scheduler
  Note over J,D: Later step. The SDK calls stay the same.<br/>The APPFL scheduler, not a fixed "all sites uploaded" check, decides when to merge.
  J->>P: updateGlobalModel(round N, site)
  P->>S: Site X update is at this S3 key<br/>(scoped read credential)
  S->>ST: Read site X update
  S->>S: Scheduler holds the update.<br/>FedBuff: merge once K sites are in.<br/>FedCompass: size each site's next job to its speed
  S-->>P: Pending
  P-->>J: Waiting for other sites
  alt enough sites are in
    S->>S: Aggregator merges the held updates
    S->>ST: Write version N+1 patch files,<br/>then result.json last
  else round timer runs out with too few sites
    S->>D: Warning: too few sites
    D->>D: Round failed, federation paused<br/>(same as today)
  end
  D->>ST: Does result.json exist?<br/>(same watch loop and checks as today)
  J->>P: getStatus(round N)
  P-->>J: Version N+1 ready, plus this<br/>site's local steps for round N+1
```

## 5. Open questions

1. **Optic patch format.** What an Optic patch contains determines how updates are loaded into APPFL. The alternative is a custom APPFL aggregator that calls `optic merge` directly.
2. **Update type.** Do sites send gradients or full weights?
3. **Sample counts.** FedAvg weights each site by its sample count, and diagnosis counts are currently stripped. Can per-site sample counts be shared? If not, sites are weighted equally.
4. **Authentication.** How do SDK calls authenticate, for example through the Planet 9 user session?
5. **Minimum participating sites.** APPFL's synchronous scheduler waits for every expected site. Step 1 uses the daemon's existing "enough sites accepted?" check. Step 2 would use FedBuff or a new minimum-sites option.

## 6. Next steps

| Owner | Item |
| --- | --- |
| Anthony, Xun | JS SDK spec: inputs and outputs for each call (section 3 as a starting point) |
| Anthony | FL prototype on staging, plus staging access for Argonne |
| Mohammed, Nickhill | Permission to share the daemon code |
| Matthew, Zilinghan | JS SDK and APPFL merge entrypoint |
| All | Hello world: smallest MLP on synthetic data, benchmarked end to end |
