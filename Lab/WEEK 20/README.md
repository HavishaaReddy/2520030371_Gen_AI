WEEK 20 - Comparison of Zero-Shot, Few-Shot, and Role Prompting Using a Golden Set

This experiment compares three prompting techniques using the Gemini API and a golden set of 30 questions. It evaluates the generated responses based on keyword matching to measure and compare their performance.

Files:

1. main.py – Implements the prompting techniques, evaluates responses, and generates results.
2. golden_set.json – Contains 30 questions, expected answers, and keywords for evaluation.
3. requirements.txt – Lists the required Python libraries.
4. env – Stores the Gemini API key and model configuration.
5. prompt_comparison_summary.csv – Contains the average scores of each prompting technique.
6. prompt_evaluation_results.csv – Stores detailed evaluation results for all questions.
7. prompt_comparison.png – Displays a bar graph comparing the techniques.

Output:
1. Keyword matching scores for each question.
2. Performance comparison table showing average scores.
3. CSV reports containing evaluation results.
4. Bar graph visualizing the performance of all three prompting techniques.

Conclusion: The experiment compares zero-shot, few-shot, and role prompting to understand how different prompting techniques affect LLM responses. The results help identify which technique achieves better keyword coverage for the given golden set.

