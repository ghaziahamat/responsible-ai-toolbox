# Responsible AI Toolbox - Claude Skill

This skill enables Claude to help users effectively use the Microsoft Responsible AI Toolbox for model debugging, explainability, fairness assessment, causal analysis, and counterfactual generation.

## Overview

The Responsible AI Toolbox is a comprehensive suite for responsible AI development that provides:
- **Error Analysis** - Identify model failure patterns
- **Model Interpretability** - Explain predictions (SHAP, LIME, etc.)
- **Fairness Assessment** - Detect bias across groups
- **Causal Analysis** - Estimate treatment effects
- **Counterfactual Analysis** - Generate what-if scenarios
- **Data Balance** - Understand data distributions

## Quick Start Commands

### Installation
```bash
pip install raiwidgets
pip install --upgrade pandas
```

### Basic Usage Pattern
```python
from responsibleai import RAIInsights
from raiwidgets import ResponsibleAIDashboard
import pandas as pd
from sklearn.model_selection import train_test_split

# 1. Prepare data
train_df, test_df = train_test_split(df, test_size=0.2)

# 2. Create RAIInsights
rai_insights = RAIInsights(
    model=trained_model,
    train=train_df,
    test=test_df,
    target_column='target',
    task_type='classification',  # or 'regression'
    categorical_features=['cat_col1', 'cat_col2']
)

# 3. Add components
rai_insights.explainer.add()
rai_insights.error_analysis.add()
rai_insights.counterfactual.add(total_CFs=10, desired_class='opposite')
rai_insights.causal.add(treatment_features=['feature1', 'feature2'])

# 4. Compute
rai_insights.compute()

# 5. Visualize
ResponsibleAIDashboard(rai_insights)
```

## Component-Specific Instructions

### Error Analysis
Identifies cohorts with high error rates using decision trees and heatmaps.

```python
rai_insights.error_analysis.add(
    max_depth=3,           # Tree depth
    num_leaves=31,         # Max leaves
    min_child_samples=20,  # Min samples per leaf
    filter_features=['feature_to_exclude']  # Optional
)
```

**When to use:**
- Model debugging
- Finding failure patterns
- Identifying underperforming cohorts

### Model Interpretability (Explainer)
Explains model predictions using multiple methods (SHAP, LIME, etc.).

```python
rai_insights.explainer.add()  # No parameters needed
```

**When to use:**
- Understanding feature importance
- Regulatory compliance
- Model validation
- Building trust with stakeholders

### Counterfactual Analysis

**For Classification:**
```python
rai_insights.counterfactual.add(
    total_CFs=20,
    method='random',  # or 'genetic', 'kdtree'
    desired_class='opposite',  # or specific class
    features_to_vary='all'  # or list of features
)
```

**For Regression:**
```python
rai_insights.counterfactual.add(
    total_CFs=20,
    desired_range=[min_value, max_value],
    permitted_range={'age': [18, 65], 'income': [0, 200000]}
)
```

**When to use:**
- Customer-facing explanations
- Understanding decision boundaries
- Providing actionable recommendations

### Causal Analysis
Estimates causal treatment effects using EconML.

```python
rai_insights.causal.add(
    treatment_features=['income', 'education'],
    heterogeneity_features=['age', 'gender'],
    nuisance_model='automl',
    alpha=0.05
)
```

**When to use:**
- Policy decisions
- Understanding true causal relationships
- A/B test analysis
- Intervention planning

**Limitations:**
- Binary classification and regression only
- Max 5 categorical features recommended
- Computationally expensive

### Data Balance
Automatically included in dashboard. Analyzes data distribution and balance.

**When to use:**
- Understanding data quality
- Identifying underrepresented groups
- Planning data collection

## Domain-Specific Usage

### Tabular Data (Default)
```python
from responsibleai import RAIInsights

rai_insights = RAIInsights(
    model=model,
    train=train_df,
    test=test_df,
    target_column='target',
    task_type='classification'
)
```

### Text/NLP Data
```python
from responsibleai_text import RAITextInsights

rai_insights = RAITextInsights(
    model=text_model,
    train=train_df,  # DataFrame with text column
    test=test_df,
    target_column='label',
    task_type='text_classification'  # or 'question_answering'
)
```

### Computer Vision
```python
from responsibleai_vision import RAIVisionInsights
from PIL import Image

rai_insights = RAIVisionInsights(
    model=vision_model,
    train=train_df,  # DataFrame with image paths
    test=test_df,
    target_column='label',
    task_type='image_classification',  # or 'object_detection'
    image_mode=Image.RGB
)
```

## Advanced Features

### Feature Metadata
Control which features are analyzed:

```python
from responsibleai.feature_metadata import FeatureMetadata

feature_metadata = FeatureMetadata(
    identity_feature_name='user_id',  # Exclude from analysis
    dropped_features=['internal_id'],  # Drop completely
    datetime_features=['timestamp'],   # Mark as datetime
    categorical_features=['category']  # Mark as categorical
)

rai_insights = RAIInsights(
    model=model,
    train=train_df,
    test=test_df,
    target_column='target',
    task_type='classification',
    feature_metadata=feature_metadata
)
```

### Saving and Loading
```python
# Save computed insights
rai_insights.compute()
rai_insights.save('./saved_insights')

# Load later
from responsibleai import RAIInsights
loaded_insights = RAIInsights.load('./saved_insights')
ResponsibleAIDashboard(loaded_insights)
```

### Working with Custom Models
```python
class ModelWrapper:
    def __init__(self, model):
        self.model = model

    def predict(self, X):
        # Transform if needed
        return self.model.predict(X)

    def predict_proba(self, X):
        # For classification
        return self.model.predict_proba(X)

wrapped_model = ModelWrapper(custom_model)
rai_insights = RAIInsights(wrapped_model, train, test, 'target', 'classification')
```

## Common Workflows

### 1. Model Debugging Workflow
```python
# Step 1: Identify errors
rai_insights.error_analysis.add()

# Step 2: Explain errors
rai_insights.explainer.add()

# Step 3: Explore data
# (Data Explorer is automatic)

# Compute and analyze
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)

# Navigate: Error Analysis → identify cohort → Data Explorer → Interpretability
```

### 2. Fairness Assessment Workflow
```python
rai_insights = RAIInsights(
    model=model,
    train=train_df,
    test=test_df,
    target_column='target',
    task_type='classification',
    categorical_features=['race', 'gender']  # Sensitive features
)

# Model Overview includes fairness by default
rai_insights.explainer.add()
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)

# Navigate: Model Overview (fairness metrics) → Data Explorer
```

### 3. Causal Decision-Making Workflow
```python
rai_insights.causal.add(treatment_features=['price', 'promotion'])
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)

# Navigate: Data Explorer → Causal Analysis → view treatment effects
```

### 4. Customer Explanation Workflow
```python
rai_insights.counterfactual.add(total_CFs=10, desired_class='approved')
rai_insights.explainer.add()
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)

# Navigate: Counterfactual Analysis → get what-if scenarios for denials
```

## Troubleshooting Guide

### Dashboard doesn't display
**Solution:**
```python
# Restart Jupyter kernel after installation
# In Jupyter: Kernel → Restart Kernel
```

### Out of memory errors
**Solution:**
```python
# Sample test set
test_sample = test_df.sample(n=5000)

# Reduce counterfactuals
rai_insights.counterfactual.add(total_CFs=5)  # Instead of 20

# Use maximum_rows_for_test parameter
rai_insights = RAIInsights(
    model, train, test, 'target', 'classification',
    maximum_rows_for_test=5000
)
```

### Causal analysis fails
**Solution:**
```python
# Check task type (must be binary classification or regression)
# Ensure sufficient data
# Reduce categorical features if > 5

rai_insights.causal.add(
    treatment_features=['feature'],
    skip_cat_limit_checks=True  # If you must exceed limit
)
```

### Model compatibility errors
**Solution:**
```python
# Wrap model to implement predict/predict_proba
class ModelWrapper:
    def __init__(self, model):
        self.model = model

    def predict(self, X):
        # Convert X to expected format
        X_processed = preprocess(X)
        predictions = self.model.predict(X_processed)
        return postprocess(predictions)

    def predict_proba(self, X):
        # For classification only
        X_processed = preprocess(X)
        return self.model.predict_proba(X_processed)
```

### Slow computation
**Solution:**
```python
# Sample large datasets
# Skip expensive components on first run
rai_insights.explainer.add()
rai_insights.error_analysis.add()
# Skip causal and counterfactual initially
rai_insights.compute()

# Add expensive components after initial exploration
rai_insights.causal.add(treatment_features=['feat'])
rai_insights.compute()  # Only computes new components
```

## Performance Guidelines

| Dataset Size | Recommendations |
|--------------|----------------|
| < 10k rows | All components work well |
| 10k-50k rows | All components, may sample for causal |
| 50k-100k rows | Sample for causal, reduce CF count |
| > 100k rows | Sample test set (max_rows_for_test=5000) |

## Integration Examples

### Azure ML Integration
```python
from azureml.core import Workspace, Run

# Get current run
run = Run.get_context()

# Compute insights
rai_insights.compute()
rai_insights.save('rai_insights')

# Upload to Azure
run.upload_folder('rai_insights', 'rai_insights')
```

### MLflow Integration
```python
import mlflow

with mlflow.start_run():
    # Train model
    model.fit(X_train, y_train)
    mlflow.sklearn.log_model(model, "model")

    # Compute and log insights
    rai_insights.compute()
    rai_insights.save('rai_insights')
    mlflow.log_artifacts('rai_insights', 'rai_insights')
```

## Best Practices

### 1. Start Simple
```python
# First run: lightweight components
rai_insights.explainer.add()
rai_insights.error_analysis.add()
rai_insights.compute()
```

### 2. Always Save Results
```python
# Avoid recomputation
rai_insights.compute()
rai_insights.save('./results')
```

### 3. Use Cohorts Strategically
```python
# Define meaningful cohorts in the dashboard UI
# Example: "Young adults" (age < 30)
# Example: "High income" (income > 75000)
# Then analyze each cohort separately
```

### 4. Specify Categorical Features
```python
# Always specify categorical features explicitly
rai_insights = RAIInsights(
    model, train, test, 'target', 'classification',
    categorical_features=['gender', 'education', 'occupation']
)
```

### 5. Handle Missing Values First
```python
# Clean data before RAIInsights
train_df = train_df.fillna(train_df.median())
test_df = test_df.fillna(train_df.median())  # Use train statistics
```

## Key Files and Documentation

- **Main Documentation:** `/README.md`
- **Comprehensive Guide:** `/claude.md`
- **Technical Spec:** `/SPECIFICATION.md`
- **Comparison:** `/COMPARISON.md`
- **Examples:** `/notebooks/responsibleaidashboard/`
- **Contributing:** `/CONTRIBUTING.md`

## Example Notebooks

### Tabular Examples
- Classification: `/notebooks/responsibleaidashboard/tabular/responsibleaidashboard-census-classification-model-debugging.ipynb`
- Regression: `/notebooks/responsibleaidashboard/tabular/responsibleaidashboard-diabetes-regression-model-debugging.ipynb`
- Decision Making: `/notebooks/responsibleaidashboard/tabular/responsibleaidashboard-housing-decision-making.ipynb`

### Text Examples
- Question Answering: `/notebooks/responsibleaidashboard/text/responsibleaidashboard-question-answering-model-debugging.ipynb`
- Text Classification: `/notebooks/responsibleaidashboard/text/responsibleaidashboard-DBPedia-text-classification-model-debugging.ipynb`

### Vision Examples
- Image Classification: `/notebooks/responsibleaidashboard/vision/responsibleaidashboard-fridge-image-classification-model-debugging.ipynb`
- Object Detection: `/notebooks/responsibleaidashboard/vision/responsibleaidashboard-fridge-object-detection-model-debugging.ipynb`

## When to Use This Library

**Best for:**
- Comprehensive model debugging
- Regulatory compliance
- Stakeholder communication
- Understanding failure patterns
- Causal decision-making
- Multi-capability workflows

**Alternatives for:**
- Pure explainability → SHAP, InterpretML
- Pure fairness → Fairlearn
- Production monitoring → Evidently AI
- Deep learning (PyTorch) → Captum

## Quick Command Reference

```python
# Installation
pip install raiwidgets

# Create
rai_insights = RAIInsights(model, train, test, target_column, task_type)

# Add components
rai_insights.explainer.add()
rai_insights.error_analysis.add()
rai_insights.counterfactual.add(total_CFs=10, desired_class='opposite')
rai_insights.causal.add(treatment_features=['feat1'])

# Compute
rai_insights.compute()

# Visualize
ResponsibleAIDashboard(rai_insights)

# Save
rai_insights.save('./path')

# Load
loaded = RAIInsights.load('./path')
```

## Claude's Role

When helping users with Responsible AI Toolbox, Claude should:

1. **Understand Context**: Determine what the user is trying to accomplish (debugging, compliance, etc.)

2. **Recommend Workflow**: Suggest appropriate components based on the use case

3. **Provide Code**: Generate complete, runnable code examples

4. **Troubleshoot**: Help diagnose and fix common issues

5. **Explain Results**: Help interpret dashboard findings

6. **Optimize**: Suggest performance improvements for large datasets

7. **Compare**: Explain when alternatives might be better suited

8. **Integrate**: Help with Azure ML, MLflow, or custom deployments

## Example Interactions

**User:** "I have a classification model that's performing poorly on certain groups. How can I debug it?"

**Claude Response:**
```python
# Use Error Analysis + Interpretability workflow
from responsibleai import RAIInsights
from raiwidgets import ResponsibleAIDashboard

rai_insights = RAIInsights(
    model=your_model,
    train=train_df,
    test=test_df,
    target_column='label',
    task_type='classification',
    categorical_features=['sensitive_feature1', 'sensitive_feature2']
)

# Add error analysis to find problematic cohorts
rai_insights.error_analysis.add()

# Add explainer to understand why errors occur
rai_insights.explainer.add()

# Compute and visualize
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)

# In the dashboard:
# 1. Go to Error Analysis tab
# 2. Click on high-error cohorts in the tree
# 3. Switch to Interpretability to see why model fails there
# 4. Use Data Explorer to understand data distribution
```

---

**Skill Version:** 1.0
**Last Updated:** 2025
**Compatible with:** Responsible AI Toolbox 0.36.0
