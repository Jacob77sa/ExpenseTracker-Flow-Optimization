# ExpenseTracker — DevOps პროცესის ნაკადის გაზომვა და გაუმჯობესება

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Tests](https://img.shields.io/badge/xUnit-12%2F12%20Passed-2ea44f)
![Pipeline](https://img.shields.io/badge/Pipeline%20Median-101s%20%E2%86%92%2061s%20(%E2%88%9239.6%25)-brightgreen)
![Lead Time](https://img.shields.io/badge/Lead%20Time-93s%20%E2%86%92%2052s%20(%E2%88%9244.1%25)-brightgreen)

**ExpenseTracker** არის .NET 10 (ASP.NET Core Minimal API) ვებ-აპლიკაცია სრული CI/CD პაიპლაინით (GitHub Actions, `ubuntu-24.04`), 12 ავტომატური ტესტით (xUnit), ჩაშენებული სტატუს-დეშბორდითა და ლოკალური Blue-Green სატესტო განთავსებით (ავტომატური rollback მექანიზმით).

პროექტის მიზანია კოდის ცვლილების გზის რეალური გაზომვა `commit`-იდან ავტომატურ შემოწმებამდე და სატესტო განთავსებამდე (DORA მეტრიკებით), ძირითადი შეფერხების (bottleneck) გამოვლენა, ერთი მიზნობრივი გაუმჯობესების დანერგვა და მისი ეფექტის მონაცემებითა და მტკიცებულებებით დადასტურება.

> **გარემოს შენიშვნა (Non-Production):** სატესტო განთავსება სრულდება ლოკალურად GitHub Actions runner-ზე (`production/blue` — პორტი `5001`, `production/green` — პორტი `5002`) და წარმოადგენს Blue-Green staging სიმულაციას. ქვემოთ მოცემული მაჩვენებლები **არ არის რეალური production გარემოს** მეტრიკები.

## შინაარსი
1. [პროექტის ფარგლები და არქიტექტურა](#1-პროექტის-ფარგლები-და-არქიტექტურა)
2. [პროცესის რუკა (Value Stream Map)](#2-პროცესის-რუკა-value-stream-map)
3. [შეფერხების ანალიზი, ჰიპოთეზა და გაუმჯობესება](#3-შეფერხების-ანალიზი-ჰიპოთეზა-და-გაუმჯობესება)
4. [გაზომვების შედეგები (DORA მეტრიკები)](#4-გაზომვების-შედეგები-dora-მეტრიკები)
5. [ხარისხის კონტროლი, მონიტორინგი და ავტომატური Rollback](#5-ხარისხის-კონტროლი-მონიტორინგი-და-ავტომატური-rollback)
6. [ვიზუალური მტკიცებულებები (13 სქრინშოტი)](#6-ვიზუალური-მტკიცებულებები)
7. [გაშვება და გაზომვების გამეორებადობა](#7-გაშვება-და-გაზომვების-გამეორებადობა-reproducibility)
8. [უსაფრთხოება, შეზღუდვები და შემდეგი ნაბიჯები](#8-უსაფრთხოება-შეზღუდვები-და-შემდეგი-ნაბიჯები)

---

## 1. პროექტის ფარგლები და არქიტექტურა

* **რას მოიცავს (In-Scope):**
  * ExpenseTracker REST API (`GET /`, `/health`, `/status`, `/expenses`, `/summary`, `POST /expenses`) და ვიზუალური სტატუს-დეშბორდი (`/`).
  * 12 ავტომატური unit და HTTP ინტეგრაციული ტესტი (`xUnit` + `WebApplicationFactory<Program>` — `ExpenseServiceTests`, `DashboardTests`, `ApiTests`).
  * GitHub Actions CI/CD workflow (`.github/workflows/ci-cd.yml`, `ubuntu-24.04`, `actions/checkout@v5`, `actions/setup-dotnet@v5`) — `push` და `pull_request` ტრიგერებით (`main`, `dev`).
  * Bash ავტომატიზაციის სკრიპტები (`scripts/build.sh`, `test.sh`, `deploy.sh`, `monitor.sh`, `stop.sh`) Blue-Green განთავსებითა და `/health`-ზე დაფუძნებული ავტომატური rollback-ით.
  * ექსპერიმენტული სერია `dev` ბრენჩზე (შემდგომ დამერჯილი `main`-ში): Baseline (`#3`–`#7`), ცვლილება (`#8`), Improved (`#9`–`#13`), კონტროლირებადი ჩავარდნა (`#14`) და აღდგენა (`#15`).
* **რას არ მოიცავს (Out-of-Scope):**
  * რეალურ cloud/production ინფრასტრუქტურაზე განთავსებას.
  * მონაცემთა ბაზის მიგრაციებს (აპლიკაცია იყენებს in-memory `List<Expense>` საცავს `ExpenseService`-ში).
  * მომხმარებლის ავთენტიკაციას და დატვირთვის (load/stress) ტესტირებას.

### რეპოზიტორის სტრუქტურა

```text
ExpenseTracker-Flow-Optimization/
├── .github/workflows/ci-cd.yml     # GitHub Actions CI/CD პაიპლაინი (ubuntu-24.04)
├── src/ExpenseTracker/             # ASP.NET Core Minimal API + wwwroot/index.html დეშბორდი
├── tests/ExpenseTracker.Tests/     # 12 xUnit ტესტი (ApiTests, DashboardTests, ExpenseServiceTests)
├── scripts/                        # build.sh, test.sh, deploy.sh, monitor.sh, stop.sh
├── metrics/pipeline_metrics.csv    # Baseline (#3–#7), Improved (#9–#13), Failure (#14), Recovery (#15)
├── docs/images/                    # 13 დამოწმებული სქრინშოტი (ლოგები, diff-ები, პაიპლაინი, დეშბორდი)
├── ExpenseTracker.sln              # .NET Solution ფაილი
└── README.md                       # პროექტის დოკუმენტაცია და გამეორებადობის ინსტრუქცია
```

---

## 2. პროცესის რუკა (Value Stream Map)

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

* **გამოვლენილი შეფერხება (Bottleneck):** Baseline-ის (`#3`–`#7`) timestamps-ის ანალიზმა აჩვენა, რომ `Test` job-ი დამოუკიდებლად უშვებდა `dotnet test ExpenseTracker.sln -c Release`-ს და არ იყენებდა `Build` job-ის artifact-ს (`expensetracker-app`), თუმცა კონფიგურაციაში `needs: build`-ის გამო ყოველ გაშვებაზე ელოდებოდა `Build`-ის დასრულებასა და გადაბარებას (**მედიანა 36 წმ**, დიაპაზონი 32–40 წმ).
* **ჰიპოთეზა:** `Test` job-იდან `Build`-ზე დამოკიდებულების მოხსნა და მათი პარალელური გაშვება (`Deploy`-ის დატოვებით ორივეზე დამოკიდებულად — `needs: [build, test]`) მნიშვნელოვნად შეამცირებს CI ფაზისა და სრული pipeline-ის მედიანურ დროს, ტესტების სანდოობასა და deployment gate-ის უსაფრთხოებაზე უარყოფითი გავლენის გარეშე.
* **დანერგილი ცვლილება:** commit [`e333422`](https://github.com/Jacob77sa/ExpenseTracker-Flow-Optimization/commit/e333422) (`perf(ci): parallelize build and test jobs`) — `.github/workflows/ci-cd.yml`-ში `test` job-ს მოეხსნა `needs: build`, ხოლო `deploy` job-ზე `needs: test` შეიცვალა `needs: [build, test]`-ით. `Deploy` სკრიპტი და 12 ტესტი დარჩა უცვლელი სამართლიანი შედარებისთვის.

---

## 4. გაზომვების შედეგები (DORA მეტრიკები)

* **პერიოდი:** 20/12/2026 (Baseline `#3`–`#7`: 13:47–13:59 +04:00; Improved `#9`–`#13`: 14:16–14:25 +04:00; Failure/Recovery `#14`–`#15`: 14:32–14:39 +04:00)
* **წყარო:** GitHub Actions REST API და `git log` — სრული ცხრილი იხ. [`metrics/pipeline_metrics.csv`](metrics/pipeline_metrics.csv)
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

> **შენიშვნა შერჩევაზე და სიხშირეზე:** საწყისი setup გაშვებები `#1` (`main`) და `#2` (`dev`, commit `3db1436`), ასევე ცვლილების commit `#8` (`e333422`) გამორიცხულია 5-5 გაშვებიანი სერიებიდან, რათა Baseline (`#3`–`#7`) და Improved (`#9`–`#13`) შედგებოდეს იდენტური `chore(metrics)` ცვლილებებისგან. Deployment Frequency ექსპერიმენტის სინთეტიკურ ფანჯარაში: Baseline — 5 deploy 11.98 წთ-ში (~25.0 deploy/სთ); Improved — 5 deploy 7.87 წთ-ში (~38.1 deploy/სთ). ეს ასახავს სატესტო სერიის ტემპს და არა რეალურ production რიტმს.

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

*საკონტროლო ნიშანი: `Deploy`-ის მედიანა უცვლელია (**23 წმ → 23 წმ**), რაც ადასტურებს, რომ მთელი მოგება (**−40 წმ** პაიპლაინში, **−41 წმ** Lead Time-ში) მოდის `Build` და `Test` job-ების პარალელიზაციისგან.*

---

## 5. ხარისხის კონტროლი, მონიტორინგი და ავტომატური Rollback

პროექტში მოქმედებს ხარვეზისგან დაცვის ორდონიანი მექანიზმი და რეალურ დროში მონიტორინგი:

1. **პრე-დეპლოი კარიბჭე (CI Deployment Gate, `#14 → #15`):**
   * commit `6b99915` (`#14`) განზრახ ცვლიდა `ApiTests.cs`-ში `Health_ReturnsOk` assertion-ს (`HttpStatusCode.OK → HttpStatusCode.NotFound`). `Build` დასრულდა წარმატებით (`30 წმ`), `Test` ჩავარდა (`41 წმ`, `exit code 1`), რის გამოც `Deploy` ავტომატურად გამოტოვდა (`skipped`), `deployment-logs` artifact არ შეიქმნა (შეიქმნა მხოლოდ 1 artifact — `expensetracker-app`, 62.3 KB) და გაუმართავი კოდი სატესტო სლოტზე არ მოხვდა.
   * commit `8d9ca02` (`#15`) აღადგინა სწორი assertion; სერვისი განთავსდა Green სლოტზე ხარვეზის დაფიქსირებიდან **309 წამში (5 წთ 9 წმ)**.
2. **ავტომატური Blue-Green Rollback (`scripts/deploy.sh`):**
   * ყოველი წარმატებული CI გაშვების შემდეგ `Deploy` უშვებს ვერსიას იზოლირებულ სლოტზე (`blue` — `5001` ან `green` — `5002`) და ამოწმებს `/health` endpoint-ს. workflow-ის ნაბიჯი `Verify rollback on unhealthy release` ყოველ `Deploy`-ზე სიმულირებს გაუმართავ კანდიდატს (`blue`) და ადასტურებს, რომ `production/monitoring.log`-ში იწერება `ROLLBACK reason=unhealthy-candidate slot=blue`, ხოლო აქტიური მუშა ვერსია (`port=5002 http=200`) უწყვეტად მუშაობს.
3. **ვიზუალური სტატუს-დეშბორდი (`/`):**
   * მთავარი გვერდი ყოველ 3 წამში ამოწმებს `/health` და `/status` endpoint-ებს და აჩვენებს სტატუსის ბეჯს (`healthy`/`offline`), uptime-ს, health check-ების ბოლო ისტორიას, ხარჯების ჯამსა და კატეგორიების განაწილებას.

---

## 6. ვიზუალური მტკიცებულებები

*წყარო: GitHub Actions (`Jacob77sa/ExpenseTracker-Flow-Optimization`, 20/12/2026) და ლოკალური გაშვება. არც ერთ სქრინზე არ ჩანს პაროლი, token ან საიდუმლო გასაღები.*

### 6.1 გაშვებების სრული ისტორია (`#1`–`#15`)

**საწყისი სერია — Baseline გაშვებები `#3`–`#7` (`1m 32s` – `1m 49s`) და საწყისი setup `#1`–`#2`:**
![Actions გაშვებების სია #1-#7](docs/images/baseline-list.png)

**ოპტიმიზაციის შემდგომი სერია — `#8` (`e333422`), `#9`–`#13` (`53s` – `1m 8s`), `#14` fail (`44s`) და `#15` recovery (`1m 5s`):**
![Actions გაშვებების სია #8-#15](docs/images/recovery-run.png)

### 6.2 Baseline vs Improved პაიპლაინი და ოპტიმიზაციის diff

**Baseline გაშვება `#4` (`90b6fe9`) — თანმიმდევრული `Build 30s → Test 35s → Deploy 28s`, სულ `1m 41s` (2 artifact):**
![Baseline პაიპლაინი #4](docs/images/baseline-run.png)

**ოპტიმიზაციის diff (`.github/workflows/ci-cd.yml`, commit `e333422`) — `test`-ს მოეხსნა `needs: build`, `deploy`-ზე დაყენდა `needs: [build, test]`:**
![Workflow diff e333422](docs/images/workflow-diff.png)

**Improved გაშვება `#11` (`ac55994`) — პარალელური `Build 28s ∥ Test 31s → Deploy 23s`, სულ `1m 1s` (2 artifact):**
![Improved პაიპლაინი #11](docs/images/improved-run.png)

### 6.3 ავტომატური ტესტები, Deployment Gate (`#14`), აღდგენა (`#15`) და Rollback

**12 unit და HTTP API ტესტის გაშვება (`#15`, `Run unit and API tests`: `12/12 Passed`, `0.8997s`, `0 Warnings / 0 Errors`):**
![xUnit ტესტების ლოგი #15](docs/images/tests.png)

**განზრახ ჩავარდნის diff (`tests/ExpenseTracker.Tests/ApiTests.cs`: `HttpStatusCode.OK → NotFound`):**
![Controlled failure diff](docs/images/controlled-failure-diff.png)

**კონტროლირებადი ჩავარდნა `#14` (`6b99915`) — `Build 30s` ✓, `Test 41s` ✗ (`exit code 1`), `Deploy 0s` (`skipped`), მხოლოდ 1 artifact:**
![კონტროლირებადი ჩავარდნა #14](docs/images/controlled-failure.png)

**სწორი მდგომარეობის აღდგენა `#15` (`8d9ca02`) — `Build 33s` ∥ `Test 26s` → `Deploy 26s`, სულ `1m 5s` (2 artifact):**
![აღდგენის პაიპლაინი #15](docs/images/recovery-detail.png)

**ავტომატური Blue-Green Rollback-ის ვერიფიკაცია (`#15`, `Deploy` ლოგი — `ROLLBACK reason=unhealthy-candidate slot=blue`, `HEALTHY port=5002 http=200`):**
![ავტომატური Rollback ლოგი](docs/images/rollback.png)

### 6.4 მომუშავე აპლიკაცია და ვიზუალური სტატუს-დეშბორდი

**საწყისი მდგომარეობა (Uptime `22 წმ`, 0 ხარჯი, ავტომატური `/health` მონიტორინგი):**
![დეშბორდი გაშვებისას](docs/images/app-dashboard-start.png)

**ხარჯების დამატების შემდეგ (4 ხარჯი, ჯამი `43.50`, 3 კატეგორია: `Food`, `Transport`, `Education`):**
![დეშბორდი ხარჯებით](docs/images/app-dashboard-expenses.png)

**ახალი კატეგორიის (`Drink`) დამატების შემდეგ (5 ხარჯი, ჯამი `45.00`, 4 კატეგორია):**
![დეშბორდი განახლებული კატეგორიით](docs/images/app-dashboard.png)

---

## 7. გაშვება და გაზომვების გამეორებადობა (Reproducibility)

### წინაპირობები
* [.NET 10 SDK](https://dotnet.microsoft.com/)
* `bash` (Linux / macOS / Git Bash Windows-ზე)
* `git` (და სურვილისამებრ GitHub CLI `gh` Actions API მეტრიკების ექსპორტისთვის)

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

პირდაპირ აპლიკაციისა და სტატუს-დეშბორდის სანახავად:
```bash
dotnet run --project src/ExpenseTracker/ExpenseTracker.csproj
```

### როგორ მივიღეთ თითოეული გაზომვა

1. **Baseline (`#3`–`#7`):** საწყისი თანმიმდევრული `.github/workflows/ci-cd.yml`-ით (`test` ელოდებოდა `build`-ს) გაეშვა 5 იდენტური `chore(metrics)` ცვლილება.
2. **ოპტიმიზაცია (`#8`):** შევიდა commit `e333422`, რომელმაც `build` და `test` პარალელურად გადაიყვანა (`deploy` დარჩა `needs: [build, test]`).
3. **Improved (`#9`–`#13`):** იგივე აპლიკაციითა და 12 ტესტით გაეშვა 5 შედარებადი `chore(metrics)` ცვლილება.
4. **მონაცემთა ექსპორტი:** თითოეული run-ის ზუსტი timestamps (`created_at`, `run_started_at`, `updated_at` და job/step დროები) ამოღებულია GitHub Actions REST API-დან (`/actions/runs` და `/actions/runs/{id}/jobs`), ხოლო commit-ის დროები — `git log --format="%h %cI %s"` ბრძანებით.
5. **ანალიზი:** მედიანები და პროცენტული ცვლილებები გამოთვლილია `metrics/pipeline_metrics.csv` ფაილის მიხედვით.

---

## 8. უსაფრთხოება, შეზღუდვები და შემდეგი ნაბიჯები

* **უსაფრთხოება:** რეპოზიტორში, workflow ფაილებში, ლოგებსა და 13-ვე სქრინშოტში არ ინახება არანაირი პაროლი, API token ან პირადი გასაღები. კონტროლირებადი ჩავარდნა (`#14`) და rollback ტესტირება ჩატარდა იზოლირებულ სატესტო გარემოში მომხმარებლის მონაცემების გარეშე.
* **შეზღუდვები:**
  * მცირე ნიმუში (`n = 5` თითო ფაზაში) ერთსესიან ფანჯარაში.
  * GitHub-hosted runner-ების (`ubuntu-24.04`) ბუნებრივი ვარიაცია (`Build`: 28–37 წმ, `Test`: 25–35 წმ).
  * 1–2 წამიანი საათის აცდენა (clock skew) ლოკალურ Git commit timestamp-სა და GitHub-ის სერვერის UTC დროს შორის (`#7`, `#11`–`#13`), რაც გადამოწმებულია `run created`-ის ალტერნატიული ათვლით (**−43.01%** vs **−44.09%**).
  * ლოკალური Blue-Green staging სიმულაცია რეალური production ინფრასტრუქტურის ნაცვლად.
* **შემდეგი ნაბიჯები:** NuGet პაკეტების ქეშირება (`actions/cache`) — რადგან `tests.png` ლოგიდან ჩანს, რომ 12 ტესტის გაშვება მხოლოდ `0.8997 წმ`-ს იკავებს, ხოლო `Test` job-ი სულ `26 წმ`-ს გრძელდება; `Build`-ის artifact-ზე ტესტების გაშვება `--no-build` რეჟიმით და კონტეინერიზებული staging გარემო მუდმივი მონიტორინგით (Prometheus/Grafana).
