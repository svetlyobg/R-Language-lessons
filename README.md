# R-Language-lessons

![License](https://img.shields.io/github/license/svetlyobg/R-Language-lessons)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/R-Language-lessons)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/R-Language-lessons)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/R-Language-lessons)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/R-Language-lessons)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/R-Language-lessons)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от уроци и упражнения по езика **R**, задачи с матрици и детерминанти, както и скриптове за честотен анализ на тиражите от българското Тото (5/35, 6/42, 6/49).

### Какво включва

- **16 въвеждащи урока по R** (`1.` – `16.`): оператори за присвояване, типове данни, `nchar()`, дати (`as.Date()`), логически оператори, вектори и индексиране, data frames, списъци (`list`), матрици, четене на CSV файлове (`brUsers.csv`), инсталиране и зареждане на пакети, базови графики (`hist`, `plot`, `boxplot`) и точкови диаграми с `ggplot2`.
- **Матрици и детерминанти** (`DeterminantKamelia.R`): изчисляване на детерминанта (`det()`), събиране, изваждане, поелементно умножение и обратна матрица (`solve()`).
- **Честотен анализ на Тото тиражи** (`Lottery/`): R скриптове (`6-42.r`, `LotteryNums6-49.r`), които броят честотата на изтеглените числа с `plyr::count()` и `table()`, чертаят стълбови диаграми (`barplot()`) и експортират сортираните резултати в `.csv` и `.txt` файлове (групирани по 6 числа). Включени са и изходни данни/таблици за 5/35, 6/42 и 6/49.
- **Тестов RStudio проект** (`just-tests/`): малък експеримент за четене на Excel файл (`data.xlsx`) с `readxl` и рисуване на кръгова диаграма (`pie.R`).

### Структура на хранилището

```text
R-Language-lessons/
├── just-tests/
│   ├── data.xlsx
│   ├── just-tests.Rproj
│   └── pie.R
├── Lottery/
│   ├── 5-35/
│   │   ├── 535.r
│   │   └── 535.xlsx
│   ├── 6-42/
│   │   ├── 1.first6.txt
│   │   ├── 2.second6.txt
│   │   ├── 2Col.txt
│   │   ├── 2Cols.csv
│   │   ├── 3.third6.txt
│   │   ├── 4.fouth6.txt
│   │   ├── 5.fifth6.txt
│   │   ├── 6-42.r
│   │   ├── 6.sixth6.txt
│   │   ├── 642.csv
│   │   ├── 7.seventh6.txt
│   │   └── result.csv
│   ├── 6-49/
│   │   ├── 1.first6.txt
│   │   ├── 2.second6.txt
│   │   ├── 2Col.txt
│   │   ├── 2Cols.csv
│   │   ├── 3.third6.txt
│   │   ├── 4.fouth6.txt
│   │   ├── 5.fifth6.txt
│   │   ├── 6.sixth6.txt
│   │   ├── 7.seventh6.txt
│   │   ├── 8.last6.txt
│   │   ├── 9.theLonelyNumber.txt
│   │   ├── chart.xlsx
│   │   ├── LNC.csv
│   │   ├── LNC1.csv
│   │   ├── lottery.xlsx
│   │   ├── LotteryNums6-49.r
│   │   ├── result.csv
│   │   ├── Rplot.pdf
│   │   ├── Rplot01.svg
│   │   ├── Rplot02.eps
│   │   └── tiraj.csv
│   └── числата.doc
├── 1. Intro - Assign Operators.R
├── 10. More on Data Frames.r
├── 11. Listst.r
├── 12. Matrix.r
├── 13. ReadCSVFiles.r
├── 14. InstallingPackages.r
├── 15. ChartsAndGraphics.r
├── 16. Creating Scatterplots with ggplot2.r
├── 2. DataTypes.R
├── 3. NCHAR function.R
├── 4. Dates.r
├── 5. LogicalOperators.r
├── 6. Vectors.r
├── 7. VectorTips.r
├── 8. GettingSpecificItemsFromAVector.r
├── 9. DataFrames.r
├── brUsers.csv
├── CLAUDE.md
├── DeterminantKamelia.R
├── i.txt
├── LICENSE
└── README.md
```

### Изисквания

- [R](https://www.r-project.org/) (и по избор [RStudio](https://posit.co/products/open-source/rstudio/))
- Допълнителни R пакети за част от скриптовете:

| Пакет | Използван в |
| --- | --- |
| `ggplot2` | `16. Creating Scatterplots with ggplot2.r` |
| `plyr` | `Lottery/6-42/6-42.r`, `Lottery/6-49/LotteryNums6-49.r` |
| `readxl` | `just-tests/pie.R` |
| `XML` (и `RCurl` за `getURL`) | `14. InstallingPackages.r` |

Инсталиране на пакетите в R:

```r
install.packages(c("ggplot2", "plyr", "readxl", "XML", "RCurl"))
```

### Употреба

Клонирай хранилището и стартирай избран скрипт в RStudio или от терминала:

```bash
git clone https://github.com/svetlyobg/R-Language-lessons.git
cd R-Language-lessons
Rscript "1. Intro - Assign Operators.R"
```

За скриптовете с графики (`15. ChartsAndGraphics.r`, `16. Creating Scatterplots with ggplot2.r`, `Lottery/`) отвори файла в RStudio и го изпълни ред по ред, за да видиш генерираните диаграми.

### Бележки и предупреждения

- `Lottery/6-42/6-42.r` и `Lottery/6-49/LotteryNums6-49.r` съдържат фиксиран локален път `setwd("R:\\R\\R-Language-lessons\\Lottery\\...")` — промени го към твоята локална папка преди стартиране.
- `14. InstallingPackages.r` зарежда външни уеб страници и изисква интернет връзка (както и `library(RCurl)` за `getURL()`).
- `just-tests/pie.R` е незавършен тестов скрипт (съдържа недефинирана променлива `calues`).
- `Lottery/5-35/535.r` и `i.txt` са празни файлове.

### Лиценз

Този проект се разпространява под [MIT лиценз](LICENSE).

---

## English

A collection of **R** programming language lessons and exercises, linear algebra matrix/determinant scripts, and frequency analysis scripts for Bulgarian lottery draws (Toto 5/35, 6/42, 6/49).

### What It Includes

- **16 introductory R lessons** (`1.` – `16.`): assignment operators, data types, `nchar()`, dates (`as.Date()`), logical operators, vectors and indexing, data frames, lists (`list`), matrices, reading CSV files (`brUsers.csv`), installing and loading packages, base graphics (`hist`, `plot`, `boxplot`), and scatterplots with `ggplot2`.
- **Matrices & determinants** (`DeterminantKamelia.R`): computing a determinant (`det()`), matrix addition, subtraction, element-wise multiplication, and matrix inverse (`solve()`).
- **Lottery frequency analysis** (`Lottery/`): R scripts (`6-42.r`, `LotteryNums6-49.r`) that count drawn number frequencies using `plyr::count()` and `table()`, plot bar charts (`barplot()`), and export sorted results into `.csv` and `.txt` files (grouped into sets of 6 numbers). Includes source datasets and spreadsheets for 5/35, 6/42, and 6/49.
- **Test RStudio project** (`just-tests/`): a small experiment reading an Excel spreadsheet (`data.xlsx`) with `readxl` and plotting a pie chart (`pie.R`).

### Repository Structure

```text
R-Language-lessons/
├── just-tests/
│   ├── data.xlsx
│   ├── just-tests.Rproj
│   └── pie.R
├── Lottery/
│   ├── 5-35/
│   │   ├── 535.r
│   │   └── 535.xlsx
│   ├── 6-42/
│   │   ├── 1.first6.txt
│   │   ├── 2.second6.txt
│   │   ├── 2Col.txt
│   │   ├── 2Cols.csv
│   │   ├── 3.third6.txt
│   │   ├── 4.fouth6.txt
│   │   ├── 5.fifth6.txt
│   │   ├── 6-42.r
│   │   ├── 6.sixth6.txt
│   │   ├── 642.csv
│   │   ├── 7.seventh6.txt
│   │   └── result.csv
│   ├── 6-49/
│   │   ├── 1.first6.txt
│   │   ├── 2.second6.txt
│   │   ├── 2Col.txt
│   │   ├── 2Cols.csv
│   │   ├── 3.third6.txt
│   │   ├── 4.fouth6.txt
│   │   ├── 5.fifth6.txt
│   │   ├── 6.sixth6.txt
│   │   ├── 7.seventh6.txt
│   │   ├── 8.last6.txt
│   │   ├── 9.theLonelyNumber.txt
│   │   ├── chart.xlsx
│   │   ├── LNC.csv
│   │   ├── LNC1.csv
│   │   ├── lottery.xlsx
│   │   ├── LotteryNums6-49.r
│   │   ├── result.csv
│   │   ├── Rplot.pdf
│   │   ├── Rplot01.svg
│   │   ├── Rplot02.eps
│   │   └── tiraj.csv
│   └── числата.doc
├── 1. Intro - Assign Operators.R
├── 10. More on Data Frames.r
├── 11. Listst.r
├── 12. Matrix.r
├── 13. ReadCSVFiles.r
├── 14. InstallingPackages.r
├── 15. ChartsAndGraphics.r
├── 16. Creating Scatterplots with ggplot2.r
├── 2. DataTypes.R
├── 3. NCHAR function.R
├── 4. Dates.r
├── 5. LogicalOperators.r
├── 6. Vectors.r
├── 7. VectorTips.r
├── 8. GettingSpecificItemsFromAVector.r
├── 9. DataFrames.r
├── brUsers.csv
├── CLAUDE.md
├── DeterminantKamelia.R
├── i.txt
├── LICENSE
└── README.md
```

### Requirements

- [R](https://www.r-project.org/) (and optionally [RStudio](https://posit.co/products/open-source/rstudio/))
- Additional R packages for specific scripts:

| Package | Used in |
| --- | --- |
| `ggplot2` | `16. Creating Scatterplots with ggplot2.r` |
| `plyr` | `Lottery/6-42/6-42.r`, `Lottery/6-49/LotteryNums6-49.r` |
| `readxl` | `just-tests/pie.R` |
| `XML` (and `RCurl` for `getURL`) | `14. InstallingPackages.r` |

Install the packages in R:

```r
install.packages(c("ggplot2", "plyr", "readxl", "XML", "RCurl"))
```

### Usage

Clone the repository and run any script in RStudio or from the terminal:

```bash
git clone https://github.com/svetlyobg/R-Language-lessons.git
cd R-Language-lessons
Rscript "1. Intro - Assign Operators.R"
```

For scripts that render plots (`15. ChartsAndGraphics.r`, `16. Creating Scatterplots with ggplot2.r`, `Lottery/`), open the file in RStudio and run it interactively to inspect the charts.

### Notes & Caveats

- `Lottery/6-42/6-42.r` and `Lottery/6-49/LotteryNums6-49.r` contain a hardcoded local path `setwd("R:\\R\\R-Language-lessons\\Lottery\\...")` — update it to your local directory before running.
- `14. InstallingPackages.r` fetches live web pages and requires an internet connection (as well as `library(RCurl)` for `getURL()`).
- `just-tests/pie.R` is an incomplete scratch script (references an undefined variable `calues`).
- `Lottery/5-35/535.r` and `i.txt` are empty files.

### License

This project is licensed under the [MIT License](LICENSE).
