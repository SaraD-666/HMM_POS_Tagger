README: HMM POS Tagger (Penn Treebank WSJ)
==========================================

AUTHOR
- Sara (Jingwen) Dou

OVERVIEW
- A bigram Hidden Markov Model (HMM) part-of-speech tagger for the Penn Treebank WSJ.
- Features: Laplace smoothing for transitions/emissions, OOV handling via hapax-bucket,
  lightweight rule-based emission bias, dominant-tag pruning, and small context bonuses.
- Single entry point: train_jd5668_HW3.py (Python 3, standard library only).

DATASET AND SPLITS (Penn Treebank WSJ convention)
- Training:  Sections 02-21
- Development: Section 24
- Test:       Section 23
- Other sections (00, 01, 22) are typically unused in this setup.

FILE FORMATS
1) file.pos (two columns separated by a TAB)
   - Column 1: token
   - Column 2: POS tag
   - Blank lines separate sentences
   - Used for training data, system output, and gold dev files for scoring

2) file.words (one token per line)
   - One token per line
   - Blank lines separate sentences
   - Used as input to the tagger for decoding

EXPECTED FILES (example WSJ naming)
- WSJ_02-21.pos : training corpus
- WSJ_24.words  : development input (for testing the system)
- WSJ_24.pos    : development gold (for scoring)
- WSJ_23.words  : test input to produce final submission (system output in .pos format)
- score.py      : a simple dev scorer
  Usage example:
    python3 score.py WSJ_24.pos WSJ_24_sys.pos
  This prints accuracy; you can also use UNIX diff for deeper debugging.

PROGRAM
- train_jd5668_HW3.py

INPUT AND OUTPUT FORMATS (for this program)
- Training .pos: each non-empty line is "TOKEN<space>TAG"; sentences separated by blank lines.
- Test .words: one TOKEN per line; sentences separated by blank lines.
- Output .pos: one "TOKEN<TAB>TAG" per non-empty line; keep blank lines to align sentence boundaries.

REQUIREMENTS
- Python 3.8+ (standard library only)
- UTF-8 encoding for all files

HOW TO RUN (DEVELOPMENT)
1) Decode the dev set and score:
   python train_jd5668_HW3.py WSJ_02-21.pos --tag WSJ_24.words --out_tags dev.pos \
     --oov hapaxbucket --emit_k 0.5 --lowfreq 2 --alpha 1.0 \
     --rule_eta 0.15 --dom_ratio 0.97 --dom_min_count 8
   python score.py WSJ_24.pos dev.pos

HOW TO RUN (FINAL / FULL TRAINING)
1) Merge training and development .pos into one "merged.pos".
   macOS/Linux:
     cat WSJ_02-21.pos WSJ_24.pos > merged.pos
   Windows PowerShell:
     Get-Content WSJ_02-21.pos, WSJ_24.pos | Set-Content merged.pos
2) Decode the official test input (WSJ_23.words) to produce submission.pos:
   python train_jd5668_HW3.py merged.pos --tag WSJ_23.words --out_tags submission.pos \
     --oov hapaxbucket --emit_k 0.5 --lowfreq 2 --alpha 1.0 \
     --rule_eta 0.15 --dom_ratio 0.97 --dom_min_count 8

COMMAND LINE ARGUMENTS
- train (positional): path to training .pos (or the merged .pos)
- --tag: path to .words file to decode (if omitted, the script just builds tables and prints a sanity check)
- --out_tags (default out.pos): output .pos path
- --k (default 0.5): add-k smoothing for transitions
- --emit_k (default 0.5): add-k smoothing for emissions
- --oov (hapaxbucket or constant; default hapaxbucket): OOV strategy
- --oov_const (default 1e-6): constant OOV probability when --oov constant
- --lowfreq (default 2): words with global frequency <= N are used to build hapax buckets
- --alpha (default 1.0): smoothing for hapax-bucket tag weights
- --rule_eta (default 0.2; 0..1): strength of rule-based emission bias
- --dom_ratio (default 0.95): dominant-tag pruning threshold (top-tag proportion)
- --dom_min_count (default 5): min occurrences required for a word to be eligible for pruning

MODEL DETAILS
- Transitions:
  - Tag bigrams with BOS <s> and EOS </s>
  - Laplace add-k smoothing (--k)
- Emissions:
  - Per-tag word counts
  - Laplace add-k smoothing (--emit_k)
- OOV (hapax-bucket):
  - Build bucketed tag distributions from low-frequency words (<= --lowfreq), smoothed by --alpha
  - Allocate <UNK> probability mass across tags according to the bucket distribution
- Rule-based emission bias:
  - Small log-bias based on numeric forms (digits/percent/float), punctuation, capitalization, and common suffixes
  - Spelled-out numbers bias CD; alnum hyphenated rating-like tokens (e.g., 12th-worst, Baa-1) bias JJ
  - Capitalization bias for NNP is weakened for tokens already in training vocab
  - Scaled by --rule_eta
- Dominant-tag pruning:
  - If a known word’s top tag proportion >= --dom_ratio and total count >= --dom_min_count,
    restrict its candidate tags to that single tag during Viterbi
- Light context bonuses:
  - Small bonus for VBN after BE/HAVE/GET (passive/perfect)
  - Small bonus for RP after a verb (particles: up/out/off/...)
  - Small bonus for IN for token "as"

SANITY CHECKS
- Dev accuracy:
  python score.py WSJ_24.pos dev.pos
- Line counts should match (including blank lines):
  wc -l WSJ_23.words submission.pos
- Output format check (exactly one TAB per non-empty line), example (Unix-like):
  awk 'NF>0{ if(gsub(/\t/,"&")!=1) {print "Bad line:", NR; bad=1} } END{exit bad}' submission.pos

PACKAGING NOTE (if you distribute artifacts)
- Provide: train_jd5668_HW3.py, a README, and optionally submission.pos produced from WSJ_23.words.
