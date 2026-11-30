WEEK 8 - Scaled Dot-Product Attention and Multi-Head Attention

This experiment demonstrates how the attention mechanism used in Transformer models works. It implements Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

Files: 
1. main.py:
  Implements Scaled Dot-Product Attention.
  Creates Query (Q), Key (K), and Value (V) tensors.
  Calculates attention weights and attention outputs.
  Implements Multi-Head Attention using PyTorch.
  Tests both attention mechanisms with sample inputs.
2. requirements.txt Contains the required torch

Steps to Run
1. Open the project folder in VS Code.
2. Install the required dependency: pip install torch
3. Run the program: python main.py

Output: The program displays:
  Query, Key and Value tensor shapes
  Attention weights
  Attention output
  Output shape
  Multi-Head Attention output
  Number of attention heads
  Final output shape

Sample outputs include:
  Query Shape: torch.Size([1, 3, 4])
  Key Shape: torch.Size([1, 3, 4])
  Value Shape: torch.Size([1, 3, 4])
  Output Shape: torch.Size([1, 3, 4])
  Number of Heads: 2

Final Output Shape: torch.Size([1, 3, 8])

Conclusion: In this experiment, Scaled Dot-Product Attention and Multi-Head Attention were implemented using PyTorch. The experiment helped in understanding how Transformer models use attention mechanisms to focus on important information and generate better representations of input data.
