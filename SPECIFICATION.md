# Responsible AI Toolbox - Technical Specification

**Version:** 0.36.0
**Last Updated:** 2025
**Repository:** https://github.com/microsoft/responsible-ai-toolbox
**License:** MIT

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Component Specifications](#component-specifications)
4. [Data Models and Schemas](#data-models-and-schemas)
5. [API Reference](#api-reference)
6. [Dependencies and Requirements](#dependencies-and-requirements)
7. [Performance Characteristics](#performance-characteristics)
8. [Security and Privacy](#security-and-privacy)
9. [Extensibility and Integration](#extensibility-and-integration)
10. [Testing and Quality Assurance](#testing-and-quality-assurance)

---

## 1. Executive Summary

### 1.1 Purpose

The Responsible AI Toolbox is a comprehensive, production-grade framework for responsible AI assessment and debugging. It provides:

- **Unified API** for multiple responsible AI capabilities
- **Interactive visualizations** for model and data exploration
- **Modular architecture** allowing component-level usage
- **Multi-domain support** (tabular, text, vision)
- **Enterprise integration** with Azure ML and MLflow

### 1.2 Key Metrics

| Metric | Value |
|--------|-------|
| **Total Packages** | 9 Python, 14 TypeScript libraries |
| **Lines of Code** | ~500,000+ (combined) |
| **Supported Python Versions** | 3.7 - 3.10 |
| **Supported ML Frameworks** | scikit-learn, PyTorch, TensorFlow, Keras, LightGBM, XGBoost |
| **Test Coverage** | Extensive (unit + integration + e2e) |
| **Build System** | Nx monorepo (frontend), setuptools (backend) |

### 1.3 Design Principles

1. **Modularity** - Each component can function independently
2. **Interoperability** - Integrates multiple OSS libraries under unified API
3. **Extensibility** - Plugin architecture for new components
4. **Performance** - Optimized for datasets up to 100k rows
5. **Usability** - Minimal API surface, maximal functionality

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Presentation Layer                          │
│  ┌──────────────────────┐  ┌──────────────────────┐            │
│  │  Jupyter Widget      │  │  Standalone Web App  │            │
│  │  (raiwidgets)        │  │  (dashboard)         │            │
│  └──────────┬───────────┘  └──────────┬───────────┘            │
│             │                          │                        │
│             └──────────┬───────────────┘                        │
│                        │                                        │
│  ┌─────────────────────┴──────────────────────────────────┐    │
│  │           React Component Library                      │    │
│  │  - @responsible-ai/model-assessment                    │    │
│  │  - @responsible-ai/core-ui                             │    │
│  │  - @responsible-ai/error-analysis                      │    │
│  │  - @responsible-ai/interpret                           │    │
│  │  - @responsible-ai/causality                           │    │
│  │  - @responsible-ai/counterfactuals                     │    │
│  │  - @responsible-ai/fairness                            │    │
│  └────────────────────────┬───────────────────────────────┘    │
└─────────────────────────────┼───────────────────────────────────┘
                              │ HTTP/WebSocket
┌─────────────────────────────┼───────────────────────────────────┐
│                     Application Layer                           │
│  ┌─────────────────────────┴───────────────────────────────┐    │
│  │         Flask Backend (rai_core_flask)                  │    │
│  │  - Environment detection                                │    │
│  │  - WebSocket communication                              │    │
│  │  - Session management                                   │    │
│  └─────────────────────────┬───────────────────────────────┘    │
│                            │                                    │
│  ┌─────────────────────────┴───────────────────────────────┐    │
│  │              RAIInsights Orchestrator                   │    │
│  │  Coordinates: compute, serialization, state management  │    │
│  └─────┬───────┬────────┬────────┬────────┬────────┬──────┘    │
│        │       │        │        │        │        │            │
│   ┌────┴───┐ ┌┴────┐ ┌─┴────┐ ┌─┴────┐ ┌─┴─────┐ ┌┴────────┐  │
│   │Explainer│Error │Causal│ │Counter│ │Data   │ │Model    │  │
│   │Manager │Mgr   │Mgr   │ │Mgr    │ │Balance│ │Overview │  │
│   └────┬───┘ └┬────┘ └─┬────┘ └─┬────┘ └─┬─────┘ └┬────────┘  │
└─────────┼──────┼────────┼────────┼────────┼────────┼───────────┘
          │      │        │        │        │        │
┌─────────┼──────┼────────┼────────┼────────┼────────┼───────────┐
│                     Integration Layer                           │
│  ┌───────┴──┐  ┌┴────────┐  ┌──┴───┐  ┌─┴────┐  ┌─┴────────┐  │
│  │InterpretML│ │Error    │ │EconML│ │DiCE  │ │Fairlearn │  │
│  │interpret- │ │Analysis │ │      │ │      │ │          │  │
│  │community  │ │         │ │      │ │      │ │          │  │
│  └───────────┘ └─────────┘ └──────┘ └──────┘ └──────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Package Organization

#### Python Packages (Backend)

**Core Packages:**

1. **`responsibleai`** - Main SDK for tabular data
   - Location: `/responsibleai/`
   - Entry Point: `RAIInsights` class
   - Dependencies: All other RAI packages + ML libraries

2. **`responsibleai_text`** - NLP/Text extension
   - Location: `/responsibleai_text/`
   - Entry Point: `RAITextInsights` class
   - Specializations: Question answering, text classification

3. **`responsibleai_vision`** - Computer vision extension
   - Location: `/responsibleai_vision/`
   - Entry Point: `RAIVisionInsights` class
   - Specializations: Image classification, object detection

**Component Packages:**

4. **`erroranalysis`** - Error analysis core library
   - Location: `/erroranalysis/`
   - Standalone usage supported
   - Provides: Error tree, heatmap computation

5. **`raiwidgets`** - Visualization package
   - Location: `/raiwidgets/`
   - Entry Point: `ResponsibleAIDashboard` class
   - Bundles frontend assets

**Utility Packages:**

6. **`raiutils`** - Shared utilities
   - Location: `/raiutils/`
   - Provides: Cohort management, data processing, common utilities

7. **`rai_core_flask`** - Web server infrastructure
   - Location: `/rai_core_flask/`
   - Provides: Flask app, environment detection

8. **`nlp_feature_extractors`** - NLP feature extraction
   - Location: `/nlp_feature_extractors/`
   - Bridges NLP and tabular components

9. **`rai_test_utils`** - Testing utilities
   - Location: `/rai_test_utils/`
   - Shared test fixtures and utilities

#### TypeScript/JavaScript Packages (Frontend)

**Core Libraries:**

1. **`@responsible-ai/model-assessment`** - Main dashboard component
2. **`@responsible-ai/core-ui`** - Shared UI components and utilities
3. **`@responsible-ai/mlchartlib`** - ML-specific charting library

**Feature Libraries:**

4. **`@responsible-ai/error-analysis`** - Error analysis UI
5. **`@responsible-ai/interpret`** - Interpretability UI
6. **`@responsible-ai/causality`** - Causal analysis UI
7. **`@responsible-ai/counterfactuals`** - Counterfactual UI
8. **`@responsible-ai/fairness`** - Fairness assessment UI
9. **`@responsible-ai/dataset-explorer`** - Data exploration UI
10. **`@responsible-ai/interpret-text`** - Text interpretation UI
11. **`@responsible-ai/interpret-vision`** - Vision interpretation UI
12. **`@responsible-ai/forecasting`** - Time series forecasting UI

**Support Libraries:**

13. **`@responsible-ai/localization`** - i18n support
14. **`@responsible-ai/e2e`** - E2E testing utilities

### 2.3 Data Flow

```
User Code
    ↓
RAIInsights.compute()
    ↓
┌───────────────────────────────────┐
│  Manager Orchestration            │
│  - Explainer Manager              │
│  - Error Analysis Manager         │
│  - Causal Manager                 │
│  - Counterfactual Manager         │
└─────────┬─────────────────────────┘
          ↓
┌─────────────────────────────────┐
│  Computation Phase              │
│  - Feature importance           │
│  - Error trees                  │
│  - Causal effects               │
│  - Counterfactuals              │
└─────────┬───────────────────────┘
          ↓
┌─────────────────────────────────┐
│  Serialization                  │
│  - JSON schemas                 │
│  - File system storage          │
└─────────┬───────────────────────┘
          ↓
┌─────────────────────────────────┐
│  Dashboard Rendering            │
│  - Load from RAIInsights        │
│  - Flask server (dev)           │
│  - Interactive visualization    │
└─────────────────────────────────┘
```

---

## 3. Component Specifications

### 3.1 RAIInsights Core

**Class:** `responsibleai.RAIInsights`

**Responsibilities:**
- Orchestrates all component managers
- Manages model and data state
- Coordinates computation lifecycle
- Handles serialization/deserialization
- Validates configuration

**Key Methods:**

```python
class RAIInsights:
    def __init__(
        self,
        model: Any,
        train: pd.DataFrame,
        test: pd.DataFrame,
        target_column: str,
        task_type: str,
        categorical_features: List[str] = None,
        classes: List[Any] = None,
        serializer: Optional[Serializer] = None,
        maximum_rows_for_test: int = 5000,
        feature_metadata: Optional[FeatureMetadata] = None
    )

    def compute(self) -> None
    def save(self, path: str) -> None
    @staticmethod
    def load(path: str) -> RAIInsights

    # Component properties (lazy initialization)
    @property
    def explainer(self) -> ExplainerManager

    @property
    def error_analysis(self) -> ErrorAnalysisManager

    @property
    def causal(self) -> CausalManager

    @property
    def counterfactual(self) -> CounterfactualManager

    @property
    def data_balance(self) -> DataBalanceManager
```

**Internal State:**

```python
_model: Any                          # User's ML model
_train: pd.DataFrame                 # Training data
_test: pd.DataFrame                  # Test data
_target_column: str                  # Target variable name
_task_type: str                      # 'classification' or 'regression'
_categorical_features: List[str]     # Categorical feature names
_explainer_manager: ExplainerManager
_error_analysis_manager: ErrorAnalysisManager
_causal_manager: CausalManager
_counterfactual_manager: CounterfactualManager
_data_balance_manager: DataBalanceManager
_feature_metadata: FeatureMetadata
```

### 3.2 Explainer Manager

**Class:** `responsibleai.managers.explainer_manager.ExplainerManager`

**Purpose:** Generate global and local explanations using InterpretML

**Key Methods:**

```python
class ExplainerManager:
    def add(self) -> None

    def compute(self) -> None

    def get(self) -> Dict[str, Any]

    def list(self) -> List[str]
```

**Output Schema:**

```json
{
  "globalFeatureImportance": {
    "scores": [float],
    "names": [string],
    "intercept": float
  },
  "localFeatureImportance": {
    "scores": [[float]],  // Per instance, per feature
    "intercept": [float]
  },
  "ebmGlobalExplanation": {...}  // For EBM models
}
```

**Supported Explainers:**
- **SHAP** (SHapley Additive exPlanations)
- **LIME** (Local Interpretable Model-agnostic Explanations)
- **Mimic Explainer** (global surrogate models)
- **Permutation Feature Importance**

**Configuration:**
- Automatic explainer selection based on model type
- Supports both tree-based and deep learning models
- Configurable sample size for approximation

### 3.3 Error Analysis Manager

**Class:** `responsibleai.managers.error_analysis_manager.ErrorAnalysisManager`

**Purpose:** Identify cohorts with high error rates

**Key Methods:**

```python
class ErrorAnalysisManager:
    def add(
        self,
        max_depth: int = 3,
        num_leaves: int = 31,
        min_child_samples: int = 20,
        filter_features: List[str] = None
    ) -> None

    def compute(self) -> None
```

**Output Schema:**

```json
{
  "tree": [
    {
      "arg": float,
      "badFeaturesRowCount": int,
      "condition": string,
      "error": float,
      "id": int,
      "isErrorMetric": boolean,
      "method": string,
      "nodeIndex": int,
      "nodeName": string,
      "parentId": int,
      "parentNodeName": string,
      "pathFromRoot": string,
      "size": float,
      "sourceRowKeyHash": string,
      "success": boolean
    }
  ],
  "matrix": {
    "category1": {...},
    "category2": {...},
    "values": [[float]],
    "minPredictError": float,
    "maxPredictError": float
  }
}
```

**Algorithms:**
- **Error Tree:** Decision tree trained on error indicator
- **Error Heatmap:** 2D binning of error rates
- Uses surrogate models to approximate error patterns

**Parameters:**
- `max_depth`: Maximum depth of error tree (default: 3)
- `num_leaves`: Maximum number of leaf nodes (default: 31)
- `min_child_samples`: Minimum samples per leaf (default: 20)
- `filter_features`: Features to exclude from analysis

### 3.4 Causal Manager

**Class:** `responsibleai.managers.causal_manager.CausalManager`

**Purpose:** Estimate causal treatment effects using EconML

**Key Methods:**

```python
class CausalManager:
    def add(
        self,
        treatment_features: List[str],
        heterogeneity_features: List[str] = None,
        nuisance_model: str = 'automl',
        heterogeneity_model: str = 'linear',
        alpha: float = 0.05,
        upper_bound_on_cat_expansion: int = 50,
        treatment_cost: List[float] = None,
        min_tree_leaf_samples: int = 2,
        max_tree_depth: int = 2,
        skip_cat_limit_checks: bool = False,
        categories: Union[str, List] = 'auto',
        n_jobs: int = 1,
        verbose: int = 1,
        random_state: Optional[int] = None
    ) -> None

    def compute(self) -> None

    def get(self, cohort_id: Optional[int] = None) -> Dict
```

**Output Schema:**

```json
{
  "global_effects": [
    {
      "feature": string,
      "point": float,
      "stderr": float,
      "zstat": float,
      "pvalue": float,
      "ci_lower": float,
      "ci_upper": float
    }
  ],
  "local_effects": [...],
  "policies": [
    {
      "treatment_feature": string,
      "control_treatment": float,
      "recommended_policy_gains": [float],
      "policy_tree": {...}
    }
  ]
}
```

**Supported Methods:**
- **Double ML** (Double/Debiased Machine Learning)
- **DR Learner** (Doubly Robust Learner)
- **Forest DR Learner** (Forest-based DR)

**Limitations:**
- Binary classification and regression only
- Maximum 5 categorical features (configurable)
- Requires sufficient sample size for reliable estimates

### 3.5 Counterfactual Manager

**Class:** `responsibleai.managers.counterfactual_manager.CounterfactualManager`

**Purpose:** Generate diverse counterfactual examples using DiCE

**Key Methods:**

```python
class CounterfactualManager:
    def add(
        self,
        total_CFs: int = 10,
        method: str = 'random',
        desired_class: Union[str, int, List] = 'opposite',
        desired_range: List[float] = None,
        permitted_range: Dict[str, List] = None,
        features_to_vary: List[str] = 'all',
        feature_importance: bool = True
    ) -> None

    def compute(self) -> None
```

**Output Schema:**

```json
{
  "counterfactuals": [
    {
      "original": {feature: value},
      "counterfactual_examples": [
        {feature: value},
        ...
      ],
      "desired_class": int/float,
      "diversity": float
    }
  ],
  "feature_importance": [
    {
      "feature": string,
      "importance": float
    }
  ]
}
```

**Generation Methods:**
- **Random:** Random sampling with constraints
- **Genetic:** Genetic algorithm optimization
- **KD-Tree:** Nearest neighbor search in feature space

**Parameters:**
- `total_CFs`: Number of counterfactuals per instance
- `desired_class`: Target class for classification
- `desired_range`: Target range for regression
- `permitted_range`: Valid ranges for features
- `features_to_vary`: Subset of features to modify

### 3.6 Data Balance Manager

**Class:** `responsibleai.managers.data_balance_manager.DataBalanceManager`

**Purpose:** Analyze data distribution and balance

**Key Methods:**

```python
class DataBalanceManager:
    def add(self) -> None

    def compute(self) -> None
```

**Metrics:**
- **Class Balance:** Distribution of target variable
- **Feature Balance:** Distribution of features across classes
- **Distribution Balance:** Statistical measures of balance
- **Aggregate Balance:** Composite balance measures

---

## 4. Data Models and Schemas

### 4.1 RAIInsights Serialization Format

Saved using `rai_insights.save(path)`:

```
path/
├── config.json                    # RAIInsights configuration
├── model.pkl                      # Serialized model (if not custom)
├── train.parquet                  # Training data
├── test.parquet                   # Test data
├── explainer/
│   ├── global_explanation.json
│   └── local_explanation.json
├── error_analysis/
│   ├── tree.json
│   └── matrix.json
├── causal/
│   └── causal_results.json
├── counterfactual/
│   └── counterfactuals.json
└── data_balance/
    └── balance_metrics.json
```

### 4.2 Config Schema

**config.json:**

```json
{
  "version": "0.36.0",
  "model_id": "uuid",
  "task_type": "classification | regression",
  "target_column": "string",
  "categorical_features": ["string"],
  "classes": ["string | int"],
  "feature_metadata": {
    "identity_feature_name": "string",
    "datetime_features": ["string"],
    "dropped_features": ["string"],
    "categorical_features": ["string"]
  },
  "maximum_rows_for_test": 5000,
  "components": {
    "explainer": {"enabled": true},
    "error_analysis": {
      "enabled": true,
      "config": {
        "max_depth": 3,
        "num_leaves": 31,
        "min_child_samples": 20
      }
    },
    "causal": {
      "enabled": true,
      "config": {
        "treatment_features": ["string"]
      }
    },
    "counterfactual": {
      "enabled": true,
      "config": {
        "total_CFs": 10,
        "desired_class": "opposite"
      }
    }
  }
}
```

### 4.3 Cohort Schema

```json
{
  "cohort_id": 0,
  "name": "string",
  "cohort_filter_list": [
    {
      "method": "less | greater | equal | includes | excludes | in_the_range",
      "arg": [value],
      "column": "string"
    }
  ],
  "size": 1000
}
```

---

## 5. API Reference

### 5.1 RAIInsights API

#### Constructor

```python
RAIInsights(
    model: Any,
    train: pd.DataFrame,
    test: pd.DataFrame,
    target_column: str,
    task_type: str,
    categorical_features: Optional[List[str]] = None,
    classes: Optional[List[Any]] = None,
    serializer: Optional[Serializer] = None,
    maximum_rows_for_test: int = 5000,
    feature_metadata: Optional[FeatureMetadata] = None
)
```

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `model` | Any | Trained ML model with `predict` or `predict_proba` | Yes |
| `train` | pd.DataFrame | Training data including target | Yes |
| `test` | pd.DataFrame | Test data including target | Yes |
| `target_column` | str | Name of target column | Yes |
| `task_type` | str | 'classification' or 'regression' | Yes |
| `categorical_features` | List[str] | List of categorical feature names | No |
| `classes` | List[Any] | Class labels for classification | No |
| `serializer` | Serializer | Custom model serializer | No |
| `maximum_rows_for_test` | int | Max rows to use from test set | No |
| `feature_metadata` | FeatureMetadata | Additional feature metadata | No |

#### Methods

**compute()**
```python
def compute(self) -> None
```
Computes all configured components. Must be called before visualization.

**save()**
```python
def save(self, path: str) -> None
```
Saves computed insights to disk.

**load()** (class method)
```python
@staticmethod
def load(path: str) -> RAIInsights
```
Loads previously saved insights.

**get_data()**
```python
def get_data(self) -> Tuple[pd.DataFrame, pd.DataFrame]
```
Returns train and test DataFrames.

### 5.2 Component Manager APIs

#### ExplainerManager

```python
# Add explainer (no parameters)
rai_insights.explainer.add()

# Get explanations
explanations = rai_insights.explainer.get()
```

#### ErrorAnalysisManager

```python
# Add error analysis
rai_insights.error_analysis.add(
    max_depth=3,
    num_leaves=31,
    min_child_samples=20,
    filter_features=['feature1', 'feature2']
)

# Get error reports
error_report = rai_insights.error_analysis.get()
```

#### CausalManager

```python
# Add causal analysis
rai_insights.causal.add(
    treatment_features=['income', 'education'],
    heterogeneity_features=['age', 'gender'],
    nuisance_model='automl',
    heterogeneity_model='linear',
    alpha=0.05
)

# Get causal effects
effects = rai_insights.causal.get()
```

#### CounterfactualManager

```python
# Classification
rai_insights.counterfactual.add(
    total_CFs=20,
    desired_class='opposite',
    features_to_vary='all'
)

# Regression
rai_insights.counterfactual.add(
    total_CFs=20,
    desired_range=[100, 200],
    permitted_range={'age': [18, 65]}
)

# Get counterfactuals
cfs = rai_insights.counterfactual.get()
```

### 5.3 Text and Vision APIs

#### RAITextInsights

```python
from responsibleai_text import RAITextInsights

rai_text = RAITextInsights(
    model=text_model,
    train=train_df,
    test=test_df,
    target_column='label',
    task_type='text_classification'
)
```

#### RAIVisionInsights

```python
from responsibleai_vision import RAIVisionInsights

rai_vision = RAIVisionInsights(
    model=vision_model,
    train=train_df,  # DataFrame with image paths
    test=test_df,
    target_column='label',
    task_type='image_classification',
    image_mode=PIL.Image.RGB,
    classes=class_names
)
```

---

## 6. Dependencies and Requirements

### 6.1 Python Dependencies

#### Core Dependencies (responsibleai)

```
dice-ml >= 0.11, < 0.12
econml >= 0.14.1
statsmodels < 0.14.0
jsonschema
erroranalysis >= 0.5.4
interpret-community >= 0.31.0
lightgbm >= 2.0.11
numpy >= 1.17.2, <= 1.26.2
numba <= 0.58.1
pandas >= 0.25.1, < 2.0.0
scikit-learn >= 0.22.1, != 1.1, <= 1.5.1
scipy >= 1.4.1
semver ~= 2.13.0
ml-wrappers
networkx <= 2.5
ipykernel (version based on Python version)
raiutils >= 0.4.2
```

#### Widget Dependencies (raiwidgets)

```
numpy >= 1.17.2, <= 1.26.2
pandas >= 0.25.1, < 2.0.0
scipy >= 1.4.1
rai-core-flask >= 0.7.6
scikit-learn >= 0.22.1
lightgbm >= 2.0.11
erroranalysis >= 0.5.4
fairlearn == 0.7.0
raiutils >= 0.4.2
```

#### Optional Dependencies

- **PyTorch** - For deep learning models
- **TensorFlow/Keras** - For deep learning models
- **Transformers** - For text models
- **torchvision** - For vision models

### 6.2 JavaScript/TypeScript Dependencies

#### Production Dependencies

```json
{
  "@fluentui/react": "8.58.0",
  "react": "^17.0.2",
  "react-dom": "^17.0.2",
  "plotly.js": "^2.27.1",
  "react-plotly.js": "^2.6.0",
  "highcharts": "^10.1.0",
  "d3-scale": "^4.0.2",
  "d3-shape": "^3.2.0",
  "d3-selection": "^3.0.0",
  "lodash": "^4.17.11"
}
```

#### Development Dependencies

```json
{
  "@nrwl/cli": "12.10.0",
  "@nrwl/workspace": "12.10.0",
  "typescript": "4.3.5",
  "jest": "27.2.3",
  "cypress": "^5.6.0"
}
```

### 6.3 System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Operating System** | Linux, macOS, Windows |
| **Python Version** | 3.7 - 3.10 |
| **Memory** | 8GB+ recommended (16GB for large datasets) |
| **Disk Space** | 500MB for installation, variable for data |
| **Browser** | Chrome 90+, Firefox 88+, Edge 90+, Safari 14+ |
| **Node.js** (dev only) | 14.x or 16.x |

---

## 7. Performance Characteristics

### 7.1 Computational Complexity

| Component | Time Complexity | Space Complexity | Notes |
|-----------|----------------|------------------|-------|
| **Explainer** | O(n × m × k) | O(n × m) | n=samples, m=features, k=iterations |
| **Error Analysis** | O(n × m × log n) | O(n) | Decision tree training |
| **Causal** | O(n² × m) | O(n × m) | Double ML with cross-fitting |
| **Counterfactual** | O(n × m² × i) | O(n × c) | i=iterations, c=CFs per sample |
| **Data Balance** | O(n × m) | O(n) | Statistical computations |

### 7.2 Scalability Guidelines

| Dataset Size | Recommendations |
|--------------|----------------|
| **< 10k rows** | All components work well |
| **10k - 50k rows** | All components, may need sampling for causal |
| **50k - 100k rows** | Sample for causal, reduce CF count |
| **> 100k rows** | Sample test set, use cohorts strategically |

### 7.3 Optimization Techniques

1. **Sampling:** Automatic sampling of test set when > `maximum_rows_for_test`
2. **Caching:** Computed results cached in memory
3. **Lazy Loading:** Components initialized only when accessed
4. **Parallel Processing:** Multi-core utilization in econml and dice-ml
5. **Incremental Computation:** Only recompute changed components

### 7.4 Typical Computation Times

On a standard laptop (i7, 16GB RAM):

| Component | 1k rows | 10k rows | 50k rows |
|-----------|---------|----------|----------|
| **Explainer** | 2-5s | 10-30s | 1-3min |
| **Error Analysis** | 1-2s | 5-10s | 20-60s |
| **Causal** | 10-30s | 2-5min | 10-30min* |
| **Counterfactual** | 5-15s | 1-3min | 5-15min* |

*Consider sampling for large datasets

---

## 8. Security and Privacy

### 8.1 Data Handling

- **Local Processing:** All computation happens locally, no data sent to external servers
- **In-Memory:** Data kept in memory during computation
- **Serialization:** Data saved to disk only via explicit `save()` call
- **No Telemetry:** No usage data collected by default

### 8.2 Model Security

- **Model Serialization:** Uses pickle by default (security risk with untrusted models)
- **Custom Serializers:** Support for custom serializers to avoid pickle
- **Model Isolation:** Model wrapped to prevent unintended access

### 8.3 Privacy Considerations

**Identity Features:**
- Mark identity features using `FeatureMetadata`
- Identity features excluded from analysis
- Prevents leakage in explanations

**Sensitive Attributes:**
- No special handling by default
- User responsible for preprocessing
- Consider k-anonymity or differential privacy pre-processing

**Dashboard Display:**
- Raw data displayed in Data Explorer
- Consider data masking for production use
- Filter sensitive columns before creating RAIInsights

### 8.4 Recommendations

1. **Don't load untrusted saved RAIInsights objects** (pickle vulnerability)
2. **Anonymize data before analysis** when handling PII
3. **Use custom serializers** for production deployments
4. **Review displayed data** before sharing dashboards
5. **Implement access controls** around dashboard endpoints

---

## 9. Extensibility and Integration

### 9.1 Custom Model Integration

**Requirements:**
- Implement `predict(X)` method
- For classification: implement `predict_proba(X)` method
- Input: `numpy.ndarray` or `pandas.DataFrame`
- Output: `numpy.ndarray`

**Example:**

```python
class CustomModelWrapper:
    def __init__(self, model):
        self.model = model

    def predict(self, X):
        # Transform input if needed
        X_transformed = self.preprocess(X)
        predictions = self.model.predict(X_transformed)
        # Transform output if needed
        return self.postprocess(predictions)

    def predict_proba(self, X):
        # For classification
        X_transformed = self.preprocess(X)
        return self.model.predict_proba(X_transformed)
```

### 9.2 Custom Serializer

```python
from responsibleai.serialization_utilities import Serializer

class CustomSerializer(Serializer):
    def save(self, model, path):
        # Custom save logic
        pass

    def load(self, path):
        # Custom load logic
        return model

rai_insights = RAIInsights(
    model=model,
    train=train,
    test=test,
    target_column='target',
    task_type='classification',
    serializer=CustomSerializer()
)
```

### 9.3 Azure Machine Learning Integration

```python
from azureml.core import Workspace, Experiment
from raiwidgets import ResponsibleAIDashboard

# Connect to workspace
ws = Workspace.from_config()

# Compute insights
rai_insights.compute()

# Register with Azure ML
rai_insights.save('rai_insights')

# Upload to Azure
from azureml.core import Run
run = Run.get_context()
run.upload_folder('rai_insights', 'rai_insights')
```

### 9.4 MLflow Integration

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

    # Log metrics
    for metric_name, metric_value in metrics.items():
        mlflow.log_metric(metric_name, metric_value)
```

---

## 10. Testing and Quality Assurance

### 10.1 Test Coverage

| Package | Unit Tests | Integration Tests | E2E Tests |
|---------|-----------|-------------------|-----------|
| **responsibleai** | ✓ | ✓ | ✓ |
| **raiwidgets** | ✓ | ✓ | ✓ |
| **erroranalysis** | ✓ | ✓ | - |
| **Frontend libs** | ✓ | ✓ | ✓ (Cypress) |

### 10.2 Test Infrastructure

**Python:**
- **Framework:** pytest
- **Coverage:** pytest-cov
- **Fixtures:** Shared via rai_test_utils
- **CI:** GitHub Actions

**TypeScript:**
- **Framework:** Jest
- **UI Testing:** Enzyme + React Testing Library
- **E2E:** Cypress
- **CI:** GitHub Actions

### 10.3 Quality Checks

**Python:**
- Linting: flake8, pylint
- Type checking: mypy (partial)
- Code formatting: autopep8
- Security: bandit

**TypeScript:**
- Linting: ESLint
- Type checking: TypeScript compiler
- Code formatting: Prettier
- Build validation: Nx

### 10.4 Continuous Integration

**GitHub Actions Workflows:**
1. **CI-responsibleai-pytest.yml** - Python package tests
2. **CI-raiwidgets-pytest.yml** - Widget tests
3. **CI-typescript.yml** - Frontend tests
4. **CD.yml** - Deployment pipeline

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Cohort** | A subset of data defined by filters |
| **Counterfactual** | Alternative scenario with different outcome |
| **Error Tree** | Decision tree trained on error indicator |
| **Feature Importance** | Measure of feature's contribution to predictions |
| **Heterogeneous Effect** | Treatment effect varying across individuals |
| **RAI** | Responsible AI |
| **Treatment Effect** | Causal impact of changing a feature |
| **SHAP** | SHapley Additive exPlanations |

---

## Appendix B: Version Compatibility Matrix

| Toolbox Version | Python | Pandas | scikit-learn | numpy |
|----------------|--------|--------|--------------|-------|
| 0.36.0 | 3.7-3.10 | < 2.0.0 | 0.22-1.5.1 | <= 1.26.2 |
| 0.35.0 | 3.7-3.10 | < 2.0.0 | 0.22-1.4.2 | <= 1.26.2 |
| 0.34.0 | 3.7-3.10 | < 2.0.0 | 0.22-1.3.2 | <= 1.24.3 |

---

## Appendix C: Migration Guides

### From 0.35.x to 0.36.x

- No breaking API changes
- Updated scikit-learn support to 1.5.1
- Frontend dependency updates

### From Individual Dashboards to Unified Dashboard

**Old (InterpretML Dashboard):**
```python
from interpret_community import ExplanationDashboard
ExplanationDashboard(explanation, model, dataset=X_test)
```

**New (Responsible AI Dashboard):**
```python
from responsibleai import RAIInsights
from raiwidgets import ResponsibleAIDashboard

rai_insights = RAIInsights(model, train, test, target, task_type)
rai_insights.explainer.add()
rai_insights.compute()
ResponsibleAIDashboard(rai_insights)
```

---

**Document Version:** 1.0
**Last Updated:** 2025
**Maintained By:** Microsoft Responsible AI Team
