# ExpenseTracker — DevOps პროცესის ნაკადის გაზომვა და გაუმჯობესება

**ExpenseTracker** არის .NET 10 (ASP.NET Core Minimal API) ვებ-აპლიკაცია სრული CI/CD პაიპლაინით (GitHub Actions), 12 ავტომატური ტესტით (xUnit), ჩაშენებული სტატუს-დეშბორდითა და Blue-Green სატესტო განთავსებით (ავტომატური rollback-ით).

პროექტის მიზანია კოდის ცვლილების გზის რეალური გაზომვა `commit`-იდან ავტომატურ შემოწმებამდე და სატესტო განთავსებამდე (DORA მეტრიკებით), ძირითადი შეფერხების (bottleneck) გამოვლენა, ერთი მიზნობრივი გაუმჯობესების დანერგვა და მისი ეფექტის მონაცემებით დადასტურება.

> **გარემოს შენიშვნა (Non-Production):** სატესტო განთავსება სრულდება ლოკალურად GitHub Actions runner-ზე (`production/blue` — პორტი `5001`, `production/green` — პორტი `5002`) და წარმოადგენს Blue-Green staging სიმულაციას. ქვემოთ მოცემული მაჩვენებლები **არ არის რეალური production გარემოს** მეტრიკები.

---

## 1. პროექტის ფარგლები და არქიტექტურა

* **რას მოიცავს (In-Scope):**
  * ExpenseTracker REST API (`GET /`, `/health`, `/status`, `/expenses`, `/summary`, `POST /expenses`) და ვიზუალური სტატუს-დეშბორდი (`/`).
  * 12 ავტომატური unit და HTTP ინტეგრაციული ტესტი (`xUnit` + `WebApplicationFactory<Program>`).
  * GitHub Actions CI/CD workflow (`.github/workflows/ci-cd.yml`) — `push` და `pull_request` ტრიგერებით (`main`, `dev`).
  * Bash ავტომატიზაციის სკრიპტები (`scripts/build.sh`, `test.sh`, `deploy.sh`, `monitor.sh`, `stop.sh`) Blue-Green განთავსებითა და `/health` შემოწმების საფუძველზე ავტომატური rollback-ით.
  * Baseline (`#3`–`#7`) vs გაუმჯობესებული (`#9`–`#13`) გაზომვები, კონტროლირებადი ჩავარდნა (`#14`) და აღდგენა (`#15`).
* **რას არ მოიცავს (Out-of-Scope):**
  * რეალურ cloud/production სერვერზე განთავსებას.
  * მონაცემთა ბაზის მიგრაციებს (აპლიკაცია იყენებს in-memory `List<Expense>` საცავს `ExpenseService`-ში).
  * ავთენტიკაციას/ავტორიზაციას და დატვირთვის (load/stress) ტესტირებას.

### რეპოზიტორის სტრუქტურა

```text
ExpenseTracker-Flow-Optimization/
├── .github/workflows/ci-cd.yml     # GitHub Actions CI/CD პაიპლაინი
├── src/ExpenseTracker/             # ASP.NET Core Minimal API + wwwroot/index.html დეშბორდი
├── tests/ExpenseTracker.Tests/     # 12 xUnit ტესტი (ApiTests, DashboardTests, ExpenseServiceTests)
├── scripts/                        # build.sh, test.sh, deploy.sh, monitor.sh, stop.sh
├── metrics/pipeline_metrics.csv    # Baseline (#3–#7), Improved (#9–#13), Failure (#14), Recovery (#15)
├── docs/images/                    # პაიპლაინის, ტესტების, დეშბორდის, rollback-ისა და მეტრიკების სქრინები
├── ExpenseTracker.sln              # .NET Solution ფაილი
└── README.md                       # პროექტის დოკუმენტაცია და გამეორებადობის ინსტრუქცია
```

---

## 2. პროცესის რუკა (Value Stream Map: Baseline vs Improved)

### საწყისი ნაკადი — Baseline (`#3`–`#7`, თანმიმდევრული)
მედიანური Pipeline: **101 წმ** | მედიანური Lead Time: **93 წმ** | `Test`-ის ზედმეტი ლოდინი `Build`-ზე: **36 წმ (მედიანა)**

```mermaid
flowchart LR
    A["კოდის ცვლილება / Commit & Push"] -->|"ლოდინი: 0–2 წმ"| B["Build Job<br/>აქტიური: 34 წმ"]
    B -->|"გადაბარება: 2–3 წმ<br/>(Bottleneck: Test ელოდება 36 წმ)"| C["Test Job (12 xUnit)<br/>აქტიური: 35 წმ"]
    C -->|"გადაბარება: 3 წმ"| D["Deploy Blue→Green + Rollback Check<br/>აქტიური: 23 წმ"]
```

### გაუმჯობესებული ნაკადი — Improved (`#9`–`#13`, პარალელური CI, commit `e333422`)
მედიანური Pipeline: **61 წმ (−39.60%)** | მედიანური Lead Time: **52 წმ (−44.09%)** | CI ფაზა: **31 წმ (−54.41%)**

```mermaid
flowchart LR
    A["კოდის ცვლილება / Commit & Push"] -->|"ლოდინი: 0–2 წმ"| B["Build Job<br/>აქტიური: 31 წმ"]
    A -->|"ლოდინი: 0–2 წმ"| C["Test Job (12 xUnit)<br/>აქტიური: 31 წმ"]
    B -->|"needs: [build, test]<br/>გადაბარება: 3 წმ"| D["Deploy Blue→Green + Rollback Check<br/>აქტიური: 23 წმ"]
    C --> D
```

---

## 3. შეფერხების ანალიზი, ჰიპოთეზა და გაუმჯობესება

* **გამოვლენილი შეფერხება (Bottleneck):** Baseline-ის (`#3`–`#7`) timestamps-ის ანალიზმა აჩვენა, რომ `Test` job-ი დამოუკიდებლად უშვებდა `dotnet test ExpenseTracker.sln -c Release`-ს და არ იყენებდა `Build` job-ის artifact-ს, თუმცა კონფიგურაციაში `needs: build`-ის გამო ყოველ ჯერზე ელოდებოდა `Build`-ის დასრულებასა და გადაბარებას (**მედიანა 36 წმ**, დიაპაზონი 32–40 წმ).
* **ჰიპოთეზა:** `Test` job-იდან `Build`-ზე დამოკიდებულების მოხსნა და მათი პარალელური გაშვება (ხოლო `Deploy`-ის დატოვება ორივეზე დამოკიდებულად — `needs: [build, test]`) მნიშვნელოვნად შეამცირებს CI ფაზისა და სრული pipeline-ის მედიანურ დროს, ტესტების სანდოობასა და deployment gate-ის უსაფრთხოებაზე უარყოფითი გავლენის გარეშე.
* **დანერგილი ცვლილება:** commit `e333422` (`perf(ci): parallelize build and test jobs`) — `Build` და `Test` გაეშვა პარალელურად, ხოლო `Deploy` სკრიპტი და 12 ტესტი დარჩა უცვლელი სამართლიანი შედარებისთვის.

---

## 4. გაზომვების შედეგები (DORA მეტრიკები)

* **პერიოდი:** 20/12/2026 (Baseline: 13:47–13:59 +04:00; Improved: 14:16–14:25 +04:00; Failure/Recovery: 14:32–14:39 +04:00)
* **წყარო:** GitHub Actions REST API და `git log` — სრული მონაცემები იხ. [`metrics/pipeline_metrics.csv`](metrics/pipeline_metrics.csv)
* **შემცირების ფორმულა:** `(Baseline-ის მედიანა − ახალი მედიანა) ÷ Baseline-ის მედიანა × 100`

### შედარებითი შეჯამება: Baseline (`#3`–`#7`) vs Improved (`#9`–`#13`)

| მაჩვენებელი | ერთეული | Baseline მედიანა (დიაპაზონი) | Improved მედიანა (დიაპაზონი) | სხვაობა | ცვლილება (%) |
|---|---:|---:|---:|---:|---:|
| **Pipeline-ის ხანგრძლივობა** (`started → updated`) | წამი | **101** (92–109) | **61** (53–68) | −40 წმ | **−39.60%** |
| **CI ფაზა** (`Build` + `Test` wall-clock) | წამი | **68** (67–80) | **31** (29–37) | −37 წმ | **−54.41%** |
| **Change Lead Time** (`commit → Green deploy`) | წამი | **93** (85–101) | **52** (48–65) | −41 წმ | **−44.09%** |
| **Change Lead Time** (`run created → Green deploy`) | წამი | **93** (85–101) | **53** (47–61) | −40 წმ | **−43.01%** |
| **ლოდინის / გადაბარების დრო** (queue + handoffs) | წამი | **9** (8–9) | **6** (5–7) | −3 წმ | **−33.33%** |
| `Build` job-ის ხანგრძლივობა | წამი | **34** (30–37) | **31** (28–37) | −3 წმ | −8.82% |
| `Test` job-ის ხანგრძლივობა | წამი | **35** (29–40) | **31** (25–35) | −4 წმ | −11.43% |
| `Deploy` job-ის ხანგრძლივობა (საკონტროლო) | წამი | **23** (17–28) | **23** (18–27) | 0 წმ | **0.00%** |
| **Change Fail Rate** (შესადარებელ სერიებში) | % | **0%** (0/5) | **0%** (0/5) | 0% | უცვლელი |
| **Deployment Rework Rate** | % | **0%** (0/5) | **0%** (0/5) | 0% | უცვლელი |
| **Failed Deployment Recovery Time** (`#14 → #15`) | წამი | — | **309 წმ** (5 წთ 9 წმ) | — | Gate დადასტურდა |

> **Deployment Frequency (სინთეტიკურ სატესტო ფანჯარაში):** Baseline `#3`–`#7` — 5 განთავსება 11.98 წუთში (~25.0 deploy/სთ); Improved `#9`–`#13` — 5 განთავსება 7.87 წუთში (~38.1 deploy/სთ). მაჩვენებელი ასახავს ექსპერიმენტის სერიული გაშვების ტემპს და არა რეალურ პროდუქტიულ რიტმს.

### სრული ჩანაწერები (`#3`–`#15`)

| Run | ფაზა | Commit | სტატუსი | Build (წმ) | Test (წმ) | Deploy (წმ) | CI ფაზა (წმ) | Pipeline (წმ) | Lead Time Green (წმ) |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|
| `#3` | Baseline | `be2aa72` | success | 33 | 38 | 24 | 74 | 104 | 99 |
| `#4` | Baseline | `90b6fe9` | success | 30 | 35 | 28 | 67 | 101 | 93 |
| `#5` | Baseline | `e0a4d2d` | success | 34 | 32 | 17 | 68 | 92 | 85 |
| `#6` | Baseline | `505bede` | success | 37 | 40 | 22 | 80 | 109 | 101 |
| `#7` | Baseline | `183089c` | success | 35 | 29 | 23 | 67 | 96 | 88 |
| `#8` | Change commit | `e333422` | success | 35 | 27 | 19 | 35 | 59 | 54 |
| `#9` | Improved | `a45deb5` | success | 28 | 25 | 18 | 29 | 53 | 48 |
| `#10` | Improved | `e221602` | success | 31 | 30 | 27 | 31 | 64 | 65 |
| `#11` | Improved | `ac55994` | success | 28 | 31 | 23 | 31 | 61 | 51 |
| `#12` | Improved | `798c66d` | success | 37 | 35 | 23 | 37 | 68 | 59 |
| `#13` | Improved | `a07780a` | success | 32 | 35 | 18 | 36 | 60 | 52 |
| `#14` | Controlled failure | `6b99915` | failure | 30 | 41 (fail) | 0 (skipped) | 41 | 44 | — |
| `#15` | Recovery | `8d9ca02` | success | 33 | 26 | 26 | 33 | 65 | 60 |

*ცვლილების commit `#8` (`perf(ci): parallelize build and test jobs`) გამორიცხულია 5-იანი Improved ნიმუშიდან, რათა Baseline და Improved სერიები შედგებოდეს იდენტური `chore(metrics)` ცვლილებებისგან.*

---

## 5. ხარვეზზე რეაგირება, მონიტორინგი და ავტომატური Rollback

პროექტში უზრუნველყოფილია ხარისხის ორდონიანი კონტროლი და სერვისის ცოცხალი დაკვირვებადობა:

1. **კონტროლირებადი CI ჩავარდნა (Deployment Gate, `#14 → #15`):**
   * commit `6b99915` (`#14`) განზრახ ცვლიდა `ApiTests.cs`-ში `Health_ReturnsOk` assertion-ს (`OK → NotFound`). `Build` წარმატებით დასრულდა (30 წმ), `Test` ჩავარდა (41 წმ), რის გამოც `Deploy` ავტომატურად გამოტოვდა (`skipped`) და გაუმართავი ვერსია სატესტო სლოტზე არ მოხვდა.
   * commit `8d9ca02` (`#15`) აღადგინა სწორი assertion; სერვისი წარმატებით განთავსდა Green სლოტზე ხარვეზის დაფიქსირებიდან **309 წამში (5 წთ 9 წმ)**.
2. **ავტომატური Blue-Green Rollback (`scripts/deploy.sh`):**
   * ყოველი ახალი ვერსია ეშვება იზოლირებულ სლოტზე (`blue` — `5001` ან `green` — `5002`) და მოწმდება `/health` endpoint-ზე. თუ health check უარყოფითია, ახალი ვერსია ავტომატურად ჩერდება, `production/monitoring.log`-ში იწერება `ROLLBACK reason=unhealthy-candidate`, ხოლო წინა მუშა სლოტი აქტიური რჩება. workflow-ის ნაბიჯი `Verify rollback on unhealthy release` ამ მექანიზმს ყოველ `Deploy`-ზე ამოწმებს.
3. **ვიზუალური სტატუს-დეშბორდი (`/`):**
   * მთავარი გვერდი ყოველ 3 წამში ამოწმებს `/health` და `/status` endpoint-ებს და რეალურ დროში აჩვენებს სერვისის სტატუსს (`healthy`/`offline`), uptime-ს, health check-ების ბოლო ისტორიას, ხარჯების ჯამსა და კატეგორიების განაწილებას.

---

## 6. მტკიცებულებები და სქრინშოტები

### 6.1 CI/CD პაიპლაინი და ავტომატური ტესტები

**წარმატებით გავლილი სამსაფეხურიანი პაიპლაინი (`Build`, `Test`, `Deploy`):**
![CI/CD პაიპლაინი](docs/images/pipeline.png)

**12 unit და HTTP API ტესტის გაშვება (`xUnit`):**
![ავტომატური ტესტები](docs/images/tests.png)

**გაშვებების ისტორია და პარალელიზაციის ეფექტი (`#8`–`#15`):**
![გაშვებების შედარება](docs/images/actions-runs.png)

### 6.2 კონტროლირებადი ჩავარდნა, აღდგენა და ავტომატური Rollback

**კონტროლირებადი ჩავარდნა (`#14`, `6b99915`) — `Test` ჩავარდა, `Deploy` დაიბლოკა (`skipped`):**
![კონტროლირებადი ჩავარდნა #14](docs/images/controlled-failure-14.png)

**სწორი მდგომარეობის აღდგენა (`#15`, `8d9ca02`, `ApiTests.cs` diff):**
![აღდგენის diff #15](docs/images/recovery-diff-15.png)

**ავტომატური Blue-Green Rollback-ის ვერიფიკაცია unhealthy კანდიდატზე:**
![ავტომატური Rollback](docs/images/rollback.png)

### 6.3 მომუშავე აპლიკაცია და ვიზუალური სტატუს-დეშბორდი

**საწყისი მდგომარეობა (ცარიელი ხარჯები, ავტომატური `/health` მონიტორინგი):**
![დეშბორდი გაშვებისას](docs/images/app-dashboard-start.png)

**ხარჯების დამატების შემდეგ განახლებული ჯამი, კატეგორიები და ცხრილი:**
![დეშბორდი ხარჯებით](docs/images/app-dashboard-expenses.png)

**ახალი კატეგორიის (`Drink`) დამატების შემდეგ:**
![დეშბორდი განახლებული კატეგორიით](docs/images/app-dashboard.png)

---

## 7. გაშვება და გაზომვების გამეორებადობა (Reproducibility)

### წინაპირობები
* [.NET 10 SDK](https://dotnet.microsoft.com/)
* `bash` (Linux / macOS / Git Bash Windows-ზე)
* `git` (და სურვილისამებრ GitHub CLI `gh` API მეტრიკების გამოსატანად)

### ლოკალური აწყობა, ტესტირება და გაშვება

```bash
# 1. პროექტის აწყობა
./scripts/build.sh

# 2. 12 ავტომატური ტესტის გაშვება
./scripts/test.sh

# 3. ლოკალური Blue-Green განთავსება და health check
./scripts/deploy.sh blue 5001
./scripts/monitor.sh 5001

# 4. გაშვებული სერვისების გაჩერება
./scripts/stop.sh
```

ლოკალურად პირდაპირ დეშბორდის სანახავად:
```bash
dotnet run --project src/ExpenseTracker/ExpenseTracker.csproj
```

### როგორ მივიღეთ თითოეული გაზომვა

1. **Baseline (`#3`–`#7`):** საწყისი თანმიმდევრული `.github/workflows/ci-cd.yml`-ით (`test` ელოდებოდა `build`-ს) შესრულდა 5 იდენტური `chore(metrics)` ცვლილება.
2. **ოპტიმიზაცია (`#8`):** შეტანილი იქნა commit `e333422`, რომელმაც `build` და `test` პარალელურ რეჟიმში გადაიყვანა (`deploy` დარჩა `needs: [build, test]`).
3. **Improved (`#9`–`#13`):** იგივე აპლიკაციითა და 12 ტესტით გაეშვა 5 შედარებადი `chore(metrics)` ცვლილება.
4. **მონაცემთა ექსპორტი:** თითოეული run-ის ზუსტი timestamps (`created_at`, `run_started_at`, `updated_at` და job/step დროები) ამოღებულია GitHub Actions REST API-დან (`/actions/runs` და `/actions/runs/{id}/jobs`), ხოლო commit-ის დროები — `git log --format="%h %cI %s"` ბრძანებით.
5. **ანალიზი:** მედიანები და პროცენტული შემცირება გამოთვლილია `metrics/pipeline_metrics.csv` მონაცემებზე.

---

## 8. უსაფრთხოება და შეზღუდვები

* **უსაფრთხოება:** რეპოზიტორში, workflow ფაილებში, ლოგებსა და სქრინშოტებში არ ინახება არანაირი პაროლი, API token ან პირადი გასაღები. კონტროლირებადი ჩავარდნა (`#14`) ჩატარდა იზოლირებულ სატესტო გარემოში მომხმარებლის მონაცემების გარეშე.
* **შეზღუდვები:**
  * მცირე ნიმუში (n = 5 თითო ფაზაში) ერთსესიან ფანჯარაში.
  * GitHub-hosted runner-ების ბუნებრივი ვარიაცია (`Build`: 28–37 წმ, `Test`: 25–35 წმ).
  * 1–2 წამიანი საათის აცდენა (clock skew) ლოკალურ Git commit timestamp-სა და GitHub-ის სერვერის UTC დროს შორის (`#7`, `#11`–`#13`), რაც გადამოწმებულია `run created`-ის ალტერნატიული ათვლით (−43.01% vs −44.09%).
  * ლოკალური Blue-Green staging სიმულაცია რეალური production ინფრასტრუქტურის ნაცვლად.
* **შემდეგი ნაბიჯები:** NuGet პაკეტების ქეშირება (`actions/cache`), `Build`-ის artifact-ზე ტესტების გაშვება `--no-build` რეჟიმით და კონტეინერიზებული staging გარემო მუდმივი მონიტორინგით (Prometheus/Grafana).
