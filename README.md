# Running Local RStudio Projects on Google Colab

This guide covers a simple, repeatable workflow: develop and test your R code locally in **RStudio** with a small sample dataset, lock your packages with **`renv`**, and run the full dataset on **Google Colab** using `Rscript`.

## Workflow Overview

```mermaid
flowchart LR
    subgraph Local["Local Machine (RStudio)"]
        A["analysis.R<br/>(sample_data.csv)"] --> B["renv::snapshot()<br/>→ renv.lock"]
        B --> C["Test locally:<br/>Rscript analysis.R"]
    end

    subgraph Drive["Google Drive (My Drive/r_project)"]
        D["analysis.R<br/>renv.lock<br/>full_data.csv"]
        E["results.csv<br/>summary_plot.png"]
    end

    subgraph Colab["Google Colab (Ubuntu VM)"]
        F["Mount Drive"] --> G["Restore packages<br/>(renv::restore)"]
        G --> H["Run full dataset:<br/>Rscript analysis.R"]
    end

    C -- "Upload" --> D
    D --> F
    H -- "Write outputs" --> E
```

## Project Structure

Keep everything for your project in one folder:

```text
r_project/
├── analysis.R          # Main script (runnable top-to-bottom)
├── renv.lock           # Locked R package versions (like requirements.txt)
├── sample_data.csv     # Small file for local testing
└── full_data.csv       # Full dataset (uploaded to Google Drive for Colab)
```

---

## Step 1: Write a Script That Works Locally and on Colab

Use `commandArgs(trailingOnly = TRUE)` so you can swap the dataset path without editing your code.

Create `analysis.R`:

```r
# analysis.R
# Usage:
#   Rscript analysis.R                                  # uses sample_data.csv
#   Rscript analysis.R full_data.csv results_full.csv   # custom paths

args <- commandArgs(trailingOnly = TRUE)
input_path  <- if (length(args) >= 1) args[1] else "sample_data.csv"
output_csv  <- if (length(args) >= 2) args[2] else "results.csv"
output_plot <- if (length(args) >= 3) args[3] else "summary_plot.png"

# Always load every package explicitly at the top
library(dplyr)
library(ggplot2)

cat("Reading:", input_path, "\n")
df <- read.csv(input_path)

# Example computation
summary_df <- df |>
  group_by(category) |>
  summarise(
    n = n(),
    mean_value = mean(value, na.rm = TRUE),
    .groups = "drop"
  )

print(summary_df)
write.csv(summary_df, output_csv, row.names = FALSE)
cat("Saved table to:", output_csv, "\n")

# Save plot explicitly (no GUI window on CLI / Colab)
p <- ggplot(summary_df, aes(x = category, y = mean_value)) +
  geom_col() +
  labs(title = "Mean Value by Category", x = "Category", y = "Mean Value") +
  theme_minimal()

ggsave(output_plot, plot = p, width = 7, height = 4)
cat("Saved plot to:", output_plot, "\n")
```

To quickly generate a small `sample_data.csv` for testing:

```r
set.seed(42)
sample_df <- data.frame(
  category = sample(c("A", "B", "C"), 100, replace = TRUE),
  value = rnorm(100, mean = 50, sd = 10)
)
write.csv(sample_df, "sample_data.csv", row.names = FALSE)
```

---

## Step 2: Lock Dependencies with `renv`

In the **RStudio Console**, run this inside your project folder:

```r
# One-time setup
install.packages("renv")
renv::init()

# Install the packages your script needs
install.packages(c("dplyr", "ggplot2"))

# Save exact package versions to renv.lock
renv::snapshot()
```

> **Tip:** Whenever you add or update a package later, run `renv::snapshot()` again so `renv.lock` stays up to date.

---

## Step 3: Test with `Rscript` Locally

Before uploading, make sure your script runs cleanly in a fresh R process (this catches missing `library()` calls or variables left behind in RStudio's Environment pane):

```bash
Rscript analysis.R
```

Check that `results.csv` and `summary_plot.png` were created.

---

## Step 4: Upload to Google Drive

Create a folder on Google Drive (for example `My Drive/r_project/`) and upload:

- `analysis.R`
- `renv.lock`
- `full_data.csv`

*(You don't need to upload the local `renv/library/` folder—Colab will rebuild the packages from `renv.lock`.)*

---

## Step 5: Run on Google Colab

Open [Google Colab](https://colab.research.google.com/), create a **new Python notebook** (easiest for mounting Drive and running `Rscript`), and add these cells:

### Cell 1 — Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

### Cell 2 — Check R and Ubuntu Codename

```bash
!which Rscript
!Rscript --version
!lsb_release -cs
```

### Cell 3 — Restore Packages from `renv.lock`

Replace `<codename>` below with the output from `!lsb_release -cs` (for example `jammy` or `noble`). Using Posit Package Manager installs precompiled Linux binaries and is much faster than compiling from source.

```bash
%cd /content/drive/MyDrive/r_project
!Rscript -e " \
  options(repos = c(CRAN = 'https://packagemanager.posit.co/cran/__linux__/<codename>/latest')); \
  if (!requireNamespace('renv', quietly = TRUE)) install.packages('renv'); \
  renv::restore(prompt = FALSE) \
"
```

> **Simple alternative (for 2–5 packages):** Skip `renv` on Colab and just run:
> ```bash
> !Rscript -e "install.packages(c('dplyr', 'ggplot2'), repos = 'https://packagemanager.posit.co/cran/__linux__/<codename>/latest')"
> ```

### Cell 4 — Run the Script on the Full Dataset

```bash
!Rscript analysis.R full_data.csv results_full.csv summary_plot_full.png
```

Because your working directory is inside `/content/drive/MyDrive/r_project`, the output files (`results_full.csv` and `summary_plot_full.png`) are saved straight back to your Google Drive—even if the Colab VM later disconnects.

---

## Quick Tips & Caveats

- **GPU vs. CPU:** Colab GPUs (T4/L4/A100) do **not** automatically speed up regular R code (`dplyr`, `ggplot2`, `lm()`, loops). They only help GPU-backed packages like `torch` or `keras`. For CPU-heavy R code, use **High-RAM** CPU runtimes (Colab Pro) and parallelization (`parallel`, `future`, `furrr`).
- **Ephemeral VM storage:** Always write outputs to `/content/drive/...` rather than `/content/...` so nothing is lost when the runtime shuts down.
- **No GUI plots:** Always save plots explicitly with `ggsave()` or `png(...) ... dev.off()`.
- **Long runs:** Close unused Colab runtimes via **Runtime → Manage sessions** when you finish.
