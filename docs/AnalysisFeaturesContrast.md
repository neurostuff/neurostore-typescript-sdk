# AnalysisFeaturesContrast


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | [**AnalysisFeaturesContrastKey**](AnalysisFeaturesContrastKey.md) |  | [optional] [default to undefined]
**kind** | **string** |  | [optional] [default to undefined]
**measure** | **string** |  | [optional] [default to undefined]
**baseline_type** | **string** |  | [optional] [default to undefined]
**direction** | **string** |  | [optional] [default to undefined]
**shared** | [**AnalysisFeaturesContrastShared**](AnalysisFeaturesContrastShared.md) |  | [optional] [default to undefined]
**cells** | [**Array&lt;AnalysisContrastCell&gt;**](AnalysisContrastCell.md) | The cells of the effect, resolved from the record: which way each entered the contrast, the model term and level, and what the level carries.  | [optional] [default to undefined]
**groups** | **string** |  | [optional] [default to undefined]
**positive** | [**AnalysisFeaturesContrastPositive**](AnalysisFeaturesContrastPositive.md) |  | [optional] [default to undefined]
**negative** | [**AnalysisFeaturesContrastPositive**](AnalysisFeaturesContrastPositive.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnalysisFeaturesContrast } from './api';

const instance: AnalysisFeaturesContrast = {
    key,
    kind,
    measure,
    baseline_type,
    direction,
    shared,
    cells,
    groups,
    positive,
    negative,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
