# AnalysisQueryContrastHeld

Criteria on what the contrast holds fixed: `facet` is a condition atom (never a kind) that both sides\' cells carry, that a cell held fixed for both sides carries, or that is true of every condition of the analysis\'s tasks, and that is not a difference between the sides. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**facet** | [**AnalysisQueryValue**](AnalysisQueryValue.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnalysisQueryContrastHeld } from './api';

const instance: AnalysisQueryContrastHeld = {
    facet,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
