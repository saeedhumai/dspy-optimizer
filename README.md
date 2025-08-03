# DSPy Optimizer Learning Guide

Welcome to the DSPy Optimizer learning repository! This guide will help you understand and master the concepts of optimizing DSPy programs for better performance and accuracy.

## Overview

DSPy (Declarative Self-improving Python) is a framework for building and optimizing language model programs. This repository contains hands-on lessons that teach you how to use DSPy's optimization capabilities to improve your LM programs automatically.

## 🎯 Learning Objectives

By completing this course, you will learn how to:

- Build RAG (Retrieval-Augmented Generation) agents using DSPy
- Understand and apply DSPy optimization techniques
- Use MIPROv2 (Multi-stage Instruction Proposal and Refinement Optimizer) for program optimization
- Evaluate and compare model performance before and after optimization
- Track experiments and optimization runs using MLflow
- Implement caching strategies for efficient development

## 📚 Course Content

### Lesson 4: Optimize DSPy Agent with DSPy Optimizer

This comprehensive lesson covers:

#### 1. **Setting Up the Environment**
- OpenAI API configuration
- MLflow experiment tracking setup
- DSPy configuration with GPT-4o-mini

#### 2. **Building a RAG Agent**
- Creating a Wikipedia search tool using ColBERTv2
- Implementing ReAct (Reasoning and Acting) patterns
- Setting up question-answering workflows

#### 3. **Data Preparation**
- Loading training and validation datasets
- Understanding the dataset structure
- Preparing examples for optimization

#### 4. **DSPy Optimization with MIPROv2**
- **Bootstrap Few-shot Examples**: Automatically generating demonstration examples
- **Instruction Candidates**: Creating optimized prompts and instructions
- **Metric-driven Optimization**: Using exact match evaluation metrics
- **Multi-threaded Processing**: Leveraging parallel processing for faster optimization

#### 5. **Performance Evaluation**
- Comparing original vs. optimized model performance
- Measuring accuracy improvements (31% → 54% in the example)
- Understanding evaluation metrics and progress tracking

#### 6. **Experiment Tracking**
- MLflow integration for logging optimization runs
- Tracking hyperparameters, metrics, and model artifacts
- Monitoring optimization progress and results

## 🛠 Key Technologies and Tools

- **DSPy Framework**: The core optimization framework
- **MIPROv2**: Advanced optimization algorithm for DSPy programs
- **ColBERTv2**: Dense retrieval system for Wikipedia search
- **MLflow**: Experiment tracking and model management
- **OpenAI GPT-4o-mini**: Language model backend
- **ReAct Pattern**: Reasoning and acting framework for LM agents

## 🚀 Getting Started

### Prerequisites
- Python environment with DSPy installed
- OpenAI API key
- MLflow setup for experiment tracking
- Access to ColBERTv2 Wikipedia index

### Quick Start
1. **Environment Setup**:
   ```python
   import dspy
   dspy.configure(lm=dspy.LM("openai/gpt-4o-mini"))
   ```

2. **Build Your Agent**:
   ```python
   def search_wikipedia(query: str) -> list[str]:
       results = dspy.ColBERTv2(url="your_colbert_url")(query, k=3)
       return [x["text"] for x in results]
   
   react = dspy.ReAct("question -> answer", tools=[search_wikipedia])
   ```

3. **Optimize Your Program**:
   ```python
   tp = dspy.MIPROv2(
       metric=dspy.evaluate.answer_exact_match,
       auto="light",
       num_threads=16
   )
   
   optimized_react = tp.compile(
       react,
       trainset=trainset,
       valset=valset
   )
   ```

4. **Evaluate Performance**:
   ```python
   evaluator = dspy.Evaluate(
       metric=dspy.evaluate.answer_exact_match,
       devset=valset,
       display_table=True
   )
   
   original_score = evaluator(react)
   optimized_score = evaluator(optimized_react)
   ```

## 📊 Expected Results

The optimization process typically shows significant improvements:
- **Original Performance**: ~31% accuracy
- **Optimized Performance**: ~54% accuracy
- **Improvement**: 74% relative improvement in accuracy

## 🔧 Optimization Techniques Covered

### 1. **MIPROv2 Optimizer**
- **Light Auto Mode**: Automated optimization with reasonable defaults
- **Bootstrap Sampling**: Generating diverse few-shot examples
- **Instruction Optimization**: Refining prompts for better performance
- **Multi-stage Refinement**: Iterative improvement process

### 2. **Evaluation Strategies**
- **Exact Match Metrics**: Precise accuracy measurement
- **Progress Tracking**: Real-time optimization monitoring
- **Comparative Analysis**: Before/after performance comparison

### 3. **Caching and Efficiency**
- **Memory Caching**: Storing intermediate results for faster iteration
- **Multi-threading**: Parallel processing for scalable optimization
- **Experiment Logging**: Comprehensive tracking of optimization runs

## 📁 File Structure

```
dspy-optimizer/
├── README.md                 # This guide
├── Lesson_4.ipynb           # Main optimization lesson
├── trainset.jsonl           # Training dataset
├── valset.jsonl             # Validation dataset
├── helper.py                # Utility functions
├── memory_cache.pkl         # Cached optimization results
└── requirements.txt         # Python dependencies
```

## 🎓 Learning Path

1. **Start with Lesson 4**: Complete the notebook step by step
2. **Experiment with Parameters**: Try different optimization settings
3. **Test on Your Data**: Apply techniques to your own datasets
4. **Monitor Performance**: Use MLflow to track your experiments
5. **Iterate and Improve**: Refine your optimization strategies

## 🔍 Key Concepts to Master

- **Few-shot Learning**: Using examples to guide model behavior
- **Instruction Optimization**: Crafting effective prompts automatically
- **Metric-driven Development**: Using quantitative measures to guide optimization
- **RAG Architecture**: Combining retrieval and generation for better answers
- **Experiment Tracking**: Systematic approach to ML experiment management

## 📈 Performance Monitoring

The course demonstrates how to:
- Set up MLflow experiments for tracking
- Log optimization runs with detailed metrics
- Compare different optimization strategies
- Monitor training progress in real-time
- Analyze performance improvements quantitatively

## 🤝 Contributing

Feel free to contribute improvements, additional examples, or documentation enhancements to help others learn DSPy optimization techniques.

## 📖 Additional Resources

- [DSPy Official Documentation](https://dspy-docs.vercel.app/)
- [DSPy GitHub Repository](https://github.com/stanfordnlp/dspy)
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [ColBERT Paper](https://arxiv.org/abs/2004.12832)

---

*Happy Learning! 🚀*

Start with `Lesson_4.ipynb` to begin your journey into DSPy optimization techniques.