# AnalysisContrastCell


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sign** | **string** | positive or negative for the side the cell entered; null for a cell held fixed. | [optional] [default to undefined]
**term** | **string** |  | [optional] [default to undefined]
**term_type** | **string** |  | [optional] [default to undefined]
**level** | **string** |  | [optional] [default to undefined]
**label** | **string** |  | [optional] [default to undefined]
**conditions** | [**Array&lt;AnalysisContrastCellConditionsInner&gt;**](AnalysisContrastCellConditionsInner.md) |  | [optional] [default to undefined]
**groups** | [**Array&lt;AnalysisContrastCellGroupsInner&gt;**](AnalysisContrastCellGroupsInner.md) |  | [optional] [default to undefined]
**timepoints** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**arms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**regions** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**covariate** | **string** | For a continuous term, the assessment or term the slope is on. | [optional] [default to undefined]

## Example

```typescript
import { AnalysisContrastCell } from './api';

const instance: AnalysisContrastCell = {
    sign,
    term,
    term_type,
    level,
    label,
    conditions,
    groups,
    timepoints,
    arms,
    regions,
    covariate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
