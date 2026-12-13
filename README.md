# workflows

`boykush` owner の repo をまたいで呼ぶ reusable workflow と action の置き場。呼び出し側は、tag を添えた SHA で固定する（`@<SHA> # v<version>`）。

public にしてあるのは、個人アカウントの private repo に置いた workflow と action は同じ持ち主の private repo からしか呼べず、public な呼び出し側から使えないため。

## 置いているもの

| パス | 種類 | 役割 |
| --- | --- | --- |
| `.github/workflows/ai-review.yml` | reusable workflow | owner の PR をレビューし、Claude GitHub App として承認するか変更を求める |
| `.github/workflows/dependabot-merge.yml` | reusable workflow | Dependabot の security update を承認し、GitHub の auto-merge を有効にする |
| `.github/workflows/dependabot-merged.yml` | reusable workflow | Dependabot の PR が merge されたことを github-management に知らせる |
| `.github/workflows/agent-plugins.yml` | reusable workflow | repo が持つ Agent Plugins を apm で配れる形にし、版ごとに tag を打つ |
| `.github/actions/claude-code-token/` | composite action | Claude Code の OAuth token を Parameter Store から、呼び出した run の OIDC で読む |
| `.github/actions/github-app-token/` | composite action | GitHub App のインストールトークンを、private key を AWS KMS に置いたまま、呼び出した run の OIDC で発行する |

### ai-review

入れるかどうかは repo ごとに決める。private repo には入れない。ruleset が無く、承認が merge の条件にならないので、push 前にセッションがルールと照合するのに任せる。

入れる repo が自分で caller を置く:

```yaml
name: ai-review

on:
  pull_request:
    types: [opened, reopened, synchronize, ready_for_review]

permissions: {}

jobs:
  ai-review:
    uses: boykush/workflows/.github/workflows/ai-review.yml@<SHA> # v<version>
    permissions:
      contents: read
      pull-requests: read
      id-token: write
```

- 見るのは owner の PR だけで、draft は見ない。条件は reusable workflow の中にあるので、ほかの PR でも check は `ai-review / review` の名前で skipped になる
- 判定の基準は、今は [boykush/adr](https://github.com/boykush/adr) のルールだけ。照らし方は adr-remote-mcp の skill `adr-review` に従い、ルールの文法は `ade-rule-dsl` の reference で確かめる。接続先も skill も `apm.yml` の依存で、この repo を呼び出された SHA のまま checkout して Claude に渡す。レビューされる repo が同じ skill を持っていても、読むのはこちらの checkout の方
- 違反が無ければ承認し、あれば指摘を本文にして変更を求める。どちらも Claude GitHub App（claude[bot]）として Claude 自身が出す。action は run の OIDC を App の token に替え、終わるときに revoke するので、後の step からは出せない。Claude が打てるのは、この PR 番号と本文のファイルを名指ししたコマンドだけ。読めるのは working directory の中だけなので、その外のものが review の本文に入ることは無い
- モデルは Sonnet。`--model sonnet` と alias で指定しているので、Claude Code の既定が変わっても入れ替わらず、新しい Sonnet にはここを変えずに上がる
- 承認するかを Claude が決めるので、最後の step で、読んだ commit への claude[bot] の review が構造化出力の判定と合っているかを確かめ、合わなければ失敗する
- MCP サーバーに繋がらなければ失敗する。繋がらないまま走らせると、決定を1つも読まずに通してしまうため。サーバーを載せている cluster は夜間止まる
- レビューされる repo の tag は、その repo の `catalog-info.yaml` にある、repo と同じ名前の Component の `metadata.tags` から読み、adr サーバーへ `Adi-Tags` として渡す。tag の付いた決定のルールは、その tag を持つ repo にだけ届くため。読むのは base branch の版で、PR が tag を外してルールを逃れることはできない。Backstage は同じファイルを出しているだけなので経由しない——Backstage が落ちていても review は走る。その Component が無ければ失敗する。tag を欠いたまま走らせると、縛るルールより少ないルールで通してしまうため

入れるときに要るもの:

- その repo に [Claude GitHub App](https://github.com/apps/claude) を install する
- [infrastructure-as-code](https://github.com/boykush/infrastructure-as-code) の `terraform/variables.tf` で、`claude_code_repositories` に repo を足す
- その repo の `catalog-info.yaml` に、repo と同じ名前の Component を置き、依存を書き、当てはまる tag（boykush/adr の README の「タグ」）を付ける。書き方は skill `catalog-entity`（[backstage-app](https://github.com/boykush/backstage-app) の plugin `catalog-remote-mcp`）が持つ

caller を足す PR 自身では check が失敗する。App の token の交換は、workflow が default branch にあることを求めるため。

この repo 自身の PR も `.github/workflows/ai-review-self.yml` から ai-review にかける。ほかの repo と違って SHA で固定せず、`$/` で呼ぶ。自分の HEAD に固定すると、Renovate の bump を merge するたびに HEAD が進み、次の bump が開き続けるため。ただし ai-review.yml を変える PR は review されず、check が失敗する。claude-code-action が、呼ばれた reusable workflow が default branch の内容と同じであることを求め、違えば何もせずに終わるため。その PR は owner が ruleset を bypass して merge する。

### dependabot-merge

脆弱性の修正は Dependabot security updates が出し、版を最新に保つのは Renovate が受け持つ。この workflow は前者の PR を待たせずに merge へ運ぶ。caller と security updates の有効化は [github-management](https://github.com/boykush/github-management) が全 owned repo に配るので、repo ごとに置くものは無い。

- 対象は Dependabot が開いて Dependabot が起こした run だけ。repo に `dependabot.yml` があると version update と区別できないので手を付けない。major も人が見る
- boykush-pr-approver App で承認し、boykush-repo-writer App で auto-merge を有効にする。merge するのは GitHub で、待つのは ruleset の required checks だけ。GITHUB_TOKEN で有効にすると、その merge は main の workflow を起こさない
- どの repo で自動で merge するかは、その repo の `allow_auto_merge`（github-management）が決める。許していない repo では承認までで止め、人が merge する。許しているのに boykush-repo-writer が install されていなければ、token の発行で失敗する
- 2つの App は、infrastructure-as-code の `github_apps` で、Dependabot の run がこの file から呼んだときに限って署名を許す。job は PR のコードを checkout も実行もしないので、署名が PR の中身に渡ることは無い

### dependabot-merged

Dependabot の PR が merge されたら、github-management の期限チェックを動かす。そのチェックが、merge で直ったアラートの Issue を次の定期実行を待たずに閉じる。caller は github-management が dependabot-merge と同じく全 owned repo に配る。

- 対象は Dependabot が開いた PR の merge だけ。PR が閉じるたびに起きるが、ほかの PR では job が skipped になる
- boykush-repo-writer App の token で、github-management に `repository_dispatch`（`dependabot-merged`）を送る。送り先はこの file に書いてあり、caller からは変えられない。App は infrastructure-as-code の `github_apps` で、この file から呼んだ PR の run に限って署名を許すので、ほかの repo へ書けないようにするため
- 受けた github-management で何をするかは、その repo の `dependabot-sla` が持つ

### agent-plugins

MCP サーバーや skill を配る repo が、それを [Agent Plugins](https://agent-plugins.org/specification) の形で持ち、自分で配るためのもの。plugin はそれと一緒に変わる repo が持ち、consumer はその repo を直接引く。

入れる repo が自分で caller を置く:

```yaml
name: agent-plugins

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

jobs:
  agent-plugins:
    uses: boykush/workflows/.github/workflows/agent-plugins.yml@<SHA> # v<version>
    with:
      path: plugins
    permissions:
      contents: write
```

- `path` の下に、plugin を1つずつディレクトリで置く（`plugin.json`・`mcp.json`・`skills/`）
- apm は Agent Plugins の形を Claude と Codex へは展開しないが、`plugin.json` の隣の `apm.yml` は読み、`skills/` も自分で拾う。そこで MCP サーバーだけを書いた `apm.yml` を `plugin.json` と `mcp.json` から生成し、**commit する**。MCP サーバーを持たない plugin では依存が空になり、apm がまた Agent Plugins として扱って何も展開しないので、そのときだけ skill を並べる。PR では生成し直して差分が無いことと、使い捨ての consumer に install して MCP サーバーと skill が Claude 向けと Codex 向けの両方に落ちることを見る。手元で生成し直すなら `.github/scripts/agent-plugins.sh generate plugins`
- **版の持ち主は `plugin.json` の `version`**。default branch への push で、まだ無い `<name>--v<version>` の tag を打つ。apm の semver range が読む tag の形の1つで、consumer はこの tag に SHA を添えて固定する（`boykush/<repo>/plugins/<name>#<SHA> # <name>--v<version>`）
- PR で plugin の中身が変わったのに、その版の tag がもうあると失敗する。同じ tag のまま中身が変わると consumer に届かないため。README.md だけの変更は数えない
- apm は release の archive を checksum で固定して入れる。上げるときは workflow の `APM_VERSION` と `APM_SHA256` を一緒に変える

### github-app-token

GITHUB_TOKEN で足りない操作をする workflow が App のトークンを取るところ。App の private key は AWS KMS から出ず、run が受け取るのは JWT への署名1回分:

```yaml
      - name: Generate GitHub App token
        id: app-token
        uses: boykush/workflows/.github/actions/github-app-token@<SHA> # v<version>
        with:
          app: boykush-github-management
          permission-contents: write
```

- `app` は [infrastructure-as-code](https://github.com/boykush/infrastructure-as-code) の `terraform/variables.tf` の `github_apps` が書く App の名前で、GitHub 上の名前と同じ。KMS の alias（`alias/github-app-<app>`）も署名する role（`github-actions-github-app-<app>`）もこの名前から決まるので、呼び出し側は ARN を持たない。AWS の account と region もここが持つ
- App の client id / app id もこの名前から引く。台帳は [github-management](https://github.com/boykush/github-management) の catalog（type が `github-app` の Resource の annotation）で、action が持つのはその写し。App を足すときは両方に書く——ずれると token の発行が落ちるので、黙って別の App として署名することはない
- job に `id-token: write` が要る。署名できる repo は role の trust policy が列挙するので、新しい repo から呼ぶときは infrastructure-as-code の `github_apps` にその repo を足す
- 権限は渡したものだけがトークンに乗る。1つも渡さないと action が失敗する——App が install 時に持つ権限を丸ごと配らないため。使う scope がここに無ければ action に input を足す
- `owner` を渡すとトークンが installation 全体に広がる。zizmor の `github-app` は呼び出し側を見ても反応しない（action 越しなので）ので、広げた理由は呼び出し側にコメントで残す。実際にどちらで発行したかは run のログに出る

### claude-code-token

- role と parameter は infrastructure-as-code の `terraform/aws.tf` が作り、token を書き込むのも同じ repo の `mise run claude:token`
- 読めるのは、同じ repo の `terraform/variables.tf` にある `claude_code_repositories` に列挙した repo だけ。呼び出す repo を増やすときはそこに足す

## 変えるとき

main に merge しただけでは呼び出し側に届かない。tag は repo 全体で1本の semver で、main の commit ごとには打たず、呼び出し側に届けたい変更が入ったときに人が切る。依存の bump のような届かなくてよい変更は、次の tag まで main に溜まる。tag が増えると、[renovate-runner](https://github.com/boykush/renovate-runner) の Renovate が呼び出し側の SHA とコメントをその tag に上げる。

```sh
git tag v1.1.0 <main の commit>
git push origin refs/tags/v1.1.0
```

- 呼び出し側が input・secret・権限を変えないと壊れる変更は major を上げる。足すだけなら minor、それ以外は patch
- push した tag は動かさない。呼び出し側は SHA で固定しているので、tag を付け替えてもコメントとずれるだけで届かない
