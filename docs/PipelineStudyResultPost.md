# PipelineStudyResultPost


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**study_ids** | **Array&lt;string&gt;** |  | [default to undefined]
**id** | **string** |  | [default to undefined]
**pipeline_config_id** | **string** |  | [optional] [default to undefined]
**base_study_id** | **string** |  | [optional] [default to undefined]
**config_id** | **string** |  | [optional] [default to undefined]
**date_executed** | **string** |  | [optional] [default to undefined]
**file_inputs** | [**PipelineStudyResultFileInputs**](PipelineStudyResultFileInputs.md) |  | [optional] [default to undefined]
**parse_id** | **string** | A stored coordinate parse\&#39;s own parse_id, or the parse a study_schema extraction record read. | [optional] [readonly] [default to undefined]
**result_data** | **object** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { PipelineStudyResultPost } from './api';

const instance: PipelineStudyResultPost = {
    study_ids,
    id,
    pipeline_config_id,
    base_study_id,
    config_id,
    date_executed,
    file_inputs,
    parse_id,
    result_data,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
