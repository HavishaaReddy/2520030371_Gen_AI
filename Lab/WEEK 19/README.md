WEEK 19 - Prompt Versioning Using a Prompt Registry

This experiment demonstrates how to create and manage different versions of prompts using a prompt registry in Python. It allows users to select system and user prompt versions to generate customized prompts for a given topic.

Files:
1. main.py - Creates the prompt registry, stores different prompt versions, accepts user inputs, and displays the selected prompts1
2. requirements.txt - Lists the required dependencies.
3. prompt_registry/system/v1.txt & v2.txt - Store different versions of system prompts.
4. prompt_registry/user/v1.txt & v2.txt - Store different versions of user prompts.

Output: The program accepts a topic and prompt versions from the user and displays the corresponding system and user prompts along with their selected versions.

Sample Input:
  Topic: Machine Learning
  System Version: v1
  User Version: v2

Sample Output:
  System Prompt: You are a Python programming teacher. Explain concepts in simple language.
  User Prompt: Explain Machine Learning for a beginner with a practical example.
  Selected System Version: v1
  Selected User Version: v2

Conclusion: Successfully implemented prompt versioning using a prompt registry in Python, allowing users to store, manage, and retrieve different prompt versions.
