# How to Use

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Set your OpenAI API key as an environment variable:
```bash
export OPENAI_API_KEY="your_key"
```
Launch a Jupyter environment and execute the notebook sequentially:
```bash
jupyter lab
```

---

# Analysis Report

This study evaluates how different levels of prompt obfuscation affect the performance of a code completion model, using both text-similarity metrics (ROUGE-L F1) and execution-based functional tests from HumanEval. The overarching goal is to quantify the privacy–utility trade-off.

## Original prompts: strong utility, zero privacy
As expected, the original prompts (without obfuscation) achieve the highest overall utility. ROUGE-L scores are consistently strong, and all 20/20 completions pass the HumanEval tests. These results reflect the model’s optimal working conditions: full access to descriptive variable names, informative docstrings, and unaltered structural cues.

## Low-level obfuscation: increased privacy without functional degradation
Low obfuscation introduces minor transformations such as systematic renaming of function arguments. This raises the normalized Levenshtein privacy score slightly while keeping the semantic structure fully intact. The key empirical observation is that all 20/20 completions under low obfuscation pass the functional test—indicating no loss of real utility.

However, ROUGE-L scores decrease from an average of 0.61 to 0.43. This apparent drop in utility is not reflective of true model performance. Instead, it exposes a limitation of ROUGE-L for code evaluation: since the obfuscation replaces meaningful identifiers (e.g., a, b) with generic placeholders (e.g., var_1, var_2), ROUGE penalizes completions for lexical differences that do not affect semantics. Thus, ROUGE behaves more as a similarity-to-reference metric than a utility metric in the context of obfuscated code.

## High-level obfuscation: strong privacy at the cost of substantial utility loss
High obfuscation applies deeper transformations—including renaming the function itself, altering argument names, and simplifying docstrings. This significantly increases privacy scores (up to ~0.7), but also removes crucial semantic signals the model relies on.

Here we observe a genuine degradation in utility:

- The average ROUGE-L score drops further to ~0.31.  
- The pass rate declines sharply to 10/20 (50%), meaning half of the generated implementations fail the required functional tests.

Unlike the low obfuscation case, both utility metrics now agree: the model often cannot infer the intended behavior when the contextual and structural cues are heavily obfuscated.

## Overall relationship between privacy and utility
Across all conditions, the scatterplot reveals a clear negative trend:

- Low privacy (0.0–0.07) → high utility, high pass rates  
- High privacy (0.45–0.70) → low utility, frequent functional failures  

This empirically validates the expected privacy–utility trade-off:

As more information is stripped from the prompt, the model loses the structural grounding needed to reconstruct correct functionality.

![Privacy–Utility Plot](./scatterplot.png)
