# StoreApi

All URIs are relative to *https://neurostore.org/api*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**agentActivityGet**](#agentactivityget) | **GET** /agent-activity/ | List your agent activity|
|[**agentActivitySummariesGet**](#agentactivitysummariesget) | **GET** /agent-activity-summaries/ | Summarize agent activity on records|
|[**analysesGet**](#analysesget) | **GET** /analyses/ | GET list of analyses|
|[**analysesIdDelete**](#analysesiddelete) | **DELETE** /analyses/{id} | DELETE an analysis|
|[**analysesIdGet**](#analysesidget) | **GET** /analyses/{id} | GET an analysis|
|[**analysesIdPut**](#analysesidput) | **PUT** /analyses/{id} | PUT/update an analysis|
|[**analysesPost**](#analysespost) | **POST** /analyses/ | POST/create an analysis|
|[**analysisQueriesPost**](#analysisqueriespost) | **POST** /analysis-queries/ | Select analyses by what their extraction records say|
|[**analysisTermsGet**](#analysistermsget) | **GET** /analysis-terms/ | The values an analysis query field takes|
|[**annotationAnalysesGet**](#annotationanalysesget) | **GET** /annotation-analyses/ | Get annotation analyses|
|[**annotationAnalysesIdGet**](#annotationanalysesidget) | **GET** /annotation-analyses/{id} | Your GET endpoint|
|[**annotationAnalysesIdPut**](#annotationanalysesidput) | **PUT** /annotation-analyses/{id} | Your PUT endpoint|
|[**annotationAnalysesPost**](#annotationanalysespost) | **POST** /annotation-analyses/ | Your POST endpoint|
|[**annotationsGet**](#annotationsget) | **GET** /annotations/ | Your GET endpoint|
|[**annotationsIdDelete**](#annotationsiddelete) | **DELETE** /annotations/{id} | DELETE an annotation|
|[**annotationsIdGet**](#annotationsidget) | **GET** /annotations/{id} | Your GET endpoint|
|[**annotationsIdPut**](#annotationsidput) | **PUT** /annotations/{id} | Update an annotation|
|[**annotationsPost**](#annotationspost) | **POST** /annotations/ | Post Annotation|
|[**apiKeysGet**](#apikeysget) | **GET** /api-keys/ | List your API keys|
|[**apiKeysIdDelete**](#apikeysiddelete) | **DELETE** /api-keys/{id} | Revoke an API key|
|[**apiKeysIntrospectGet**](#apikeysintrospectget) | **GET** /api-keys/introspect | Describe the API key making the request|
|[**apiKeysPost**](#apikeyspost) | **POST** /api-keys/ | Create an API key|
|[**baseStudiesGet**](#basestudiesget) | **GET** /base-studies/ | |
|[**baseStudiesIdDelete**](#basestudiesiddelete) | **DELETE** /base-studies/{id} | Delete a base study|
|[**baseStudiesIdGet**](#basestudiesidget) | **GET** /base-studies/{id} | Your GET endpoint|
|[**baseStudiesIdPut**](#basestudiesidput) | **PUT** /base-studies/{id} | |
|[**baseStudiesPost**](#basestudiespost) | **POST** /base-studies/ | |
|[**conditionsGet**](#conditionsget) | **GET** /conditions/ | GET Conditions|
|[**conditionsIdDelete**](#conditionsiddelete) | **DELETE** /conditions/{id} | DELETE a condition|
|[**conditionsIdGet**](#conditionsidget) | **GET** /conditions/{id} | GET a condition|
|[**conditionsIdPut**](#conditionsidput) | **PUT** /conditions/{id} | PUT/update a condition|
|[**conditionsPost**](#conditionspost) | **POST** /conditions/ | POST/Create a condition|
|[**dataSourcesGet**](#datasourcesget) | **GET** /data-sources/ | GET data sources|
|[**dataSourcesIdDelete**](#datasourcesiddelete) | **DELETE** /data-sources/{id} | DELETE a data source|
|[**dataSourcesIdGet**](#datasourcesidget) | **GET** /data-sources/{id} | GET a data source|
|[**dataSourcesIdPut**](#datasourcesidput) | **PUT** /data-sources/{id} | PUT/update a data source|
|[**dataSourcesPost**](#datasourcespost) | **POST** /data-sources/ | POST/Create a data source|
|[**fulltextsGet**](#fulltextsget) | **GET** /fulltexts/ | GET full texts|
|[**fulltextsIdGet**](#fulltextsidget) | **GET** /fulltexts/{id} | GET a full text|
|[**imagesGet**](#imagesget) | **GET** /images/ | GET a list of images|
|[**imagesIdDelete**](#imagesiddelete) | **DELETE** /images/{id} | DELETE an image|
|[**imagesIdGet**](#imagesidget) | **GET** /images/{id} | GET an image|
|[**imagesIdPut**](#imagesidput) | **PUT** /images/{id} | PUT/update an image|
|[**imagesPost**](#imagespost) | **POST** /images/ | POST/create an image|
|[**journalsGet**](#journalsget) | **GET** /journals/ | GET journals|
|[**journalsIdGet**](#journalsidget) | **GET** /journals/{id} | GET a journal|
|[**neurostoreStudysetReleasesGet**](#neurostorestudysetreleasesget) | **GET** /neurostore-studyset-releases/ | GET NeuroStore studyset release list|
|[**neurostoreStudysetReleasesVersionDownloadGet**](#neurostorestudysetreleasesversiondownloadget) | **GET** /neurostore-studyset-releases/{version}/download | Download NeuroStore studyset release tarball|
|[**neurostoreStudysetReleasesVersionGet**](#neurostorestudysetreleasesversionget) | **GET** /neurostore-studyset-releases/{version} | GET NeuroStore studyset release manifest|
|[**pipelineConfigsGet**](#pipelineconfigsget) | **GET** /pipeline-configs/ | GET a list of pipeline configs|
|[**pipelineConfigsIdDelete**](#pipelineconfigsiddelete) | **DELETE** /pipeline-configs/{id} | DELETE a pipeline config by ID|
|[**pipelineConfigsIdGet**](#pipelineconfigsidget) | **GET** /pipeline-configs/{id} | GET a pipeline config by ID|
|[**pipelineConfigsIdPut**](#pipelineconfigsidput) | **PUT** /pipeline-configs/{id} | PUT/update a pipeline config by ID|
|[**pipelineConfigsPost**](#pipelineconfigspost) | **POST** /pipeline-configs/ | POST/create a pipeline config|
|[**pipelineEmbeddingsGet**](#pipelineembeddingsget) | **GET** /pipeline-embeddings/ | List pipeline embeddings|
|[**pipelineEmbeddingsIdGet**](#pipelineembeddingsidget) | **GET** /pipeline-embeddings/{id} | Get a pipeline embedding by id|
|[**pipelineStudyResultsGet**](#pipelinestudyresultsget) | **GET** /pipeline-study-results/ | GET a list of pipeline run results|
|[**pipelineStudyResultsPipelineStudyResultIdDelete**](#pipelinestudyresultspipelinestudyresultiddelete) | **DELETE** /pipeline-study-results/{pipeline_study_result_id} | DELETE a pipeline run result by ID|
|[**pipelineStudyResultsPipelineStudyResultIdGet**](#pipelinestudyresultspipelinestudyresultidget) | **GET** /pipeline-study-results/{pipeline_study_result_id} | GET a pipeline run result by ID|
|[**pipelineStudyResultsPipelineStudyResultIdPut**](#pipelinestudyresultspipelinestudyresultidput) | **PUT** /pipeline-study-results/{pipeline_study_result_id} | PUT/update a pipeline run result by ID|
|[**pipelineStudyResultsPost**](#pipelinestudyresultspost) | **POST** /pipeline-study-results/ | POST/create a pipeline run result|
|[**pipelinesGet**](#pipelinesget) | **GET** /pipelines/ | GET a list of pipelines|
|[**pipelinesIdDelete**](#pipelinesiddelete) | **DELETE** /pipelines/{id} | DELETE a pipeline by ID|
|[**pipelinesIdGet**](#pipelinesidget) | **GET** /pipelines/{id} | GET a pipeline by ID|
|[**pipelinesIdPut**](#pipelinesidput) | **PUT** /pipelines/{id} | PUT/update a pipeline by ID|
|[**pipelinesPost**](#pipelinespost) | **POST** /pipelines/ | POST/create a pipeline|
|[**pointsGet**](#pointsget) | **GET** /points/ | Get Points|
|[**pointsIdDelete**](#pointsiddelete) | **DELETE** /points/{id} | DELETE a point|
|[**pointsIdGet**](#pointsidget) | **GET** /points/{id} | GET a point|
|[**pointsIdPut**](#pointsidput) | **PUT** /points/{id} | PUT/update a point|
|[**pointsPost**](#pointspost) | **POST** /points/ | POST Points|
|[**queryDatasetGet**](#querydatasetget) | **GET** /query/{dataset} | Run an aggregate query over one dataset|
|[**queryGet**](#queryget) | **GET** /query/ | The datasets a public query reads|
|[**studiesGet**](#studiesget) | **GET** /studies/ | GET a list of studies|
|[**studiesIdDelete**](#studiesiddelete) | **DELETE** /studies/{id} | DELETE a study|
|[**studiesIdGet**](#studiesidget) | **GET** /studies/{id} | GET a study|
|[**studiesIdPut**](#studiesidput) | **PUT** /studies/{id} | PUT/update a study|
|[**studiesPost**](#studiespost) | **POST** /studies/ | POST/create a study|
|[**studySchemaUploadsPost**](#studyschemauploadspost) | **POST** /study-schema-uploads/ | Store a coordinate parse, a revision, an extraction record, or a parse with its record|
|[**studysetsGet**](#studysetsget) | **GET** /studysets/ | GET a list of studysets|
|[**studysetsIdDelete**](#studysetsiddelete) | **DELETE** /studysets/{id} | DELETE a studyset|
|[**studysetsIdGet**](#studysetsidget) | **GET** /studysets/{id} | GET a studyset|
|[**studysetsIdPut**](#studysetsidput) | **PUT** /studysets/{id} | PUT/update a studyset|
|[**studysetsPost**](#studysetspost) | **POST** /studysets/ | POST/create a studyset|
|[**tablesGet**](#tablesget) | **GET** /tables/ | GET list of tables|
|[**tablesIdDelete**](#tablesiddelete) | **DELETE** /tables/{id} | DELETE a table|
|[**tablesIdGet**](#tablesidget) | **GET** /tables/{id} | GET a table|
|[**tablesIdPut**](#tablesidput) | **PUT** /tables/{id} | PUT/update a table|
|[**tablesPost**](#tablespost) | **POST** /tables/ | POST/create a table|
|[**usersGet**](#usersget) | **GET** /users/ | Your GET endpoint|
|[**usersIdGet**](#usersidget) | **GET** /users/{id} | Individual User Profile|
|[**usersIdPut**](#usersidput) | **PUT** /users/{id} | Update Individual Profile|
|[**usersPost**](#userspost) | **POST** /users/ | |

# **agentActivityGet**
> AgentActivityList agentActivityGet()

Your writes, newest first: by default those made with your agent tokens and API keys, and with channel=browser those made in the browser. For each, when, which record, the verified channel (agent-app, on-behalf-of, api-key or browser) and the agent, tool and push the client declared in the Neurostore-Agent, Neurostore-Tool and Neurostore-Push headers. Only your own writes are listed.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let recordType: string; //the record\'s collection, as in its path (e.g. projects, studies) (optional) (default to undefined)
let recordId: Array<string>; //one or more record ids (optional) (default to undefined)
let pushId: string; //the Neurostore-Push header the writes carried (optional) (default to undefined)
let channel: Array<'agent-app' | 'on-behalf-of' | 'api-key' | 'browser'>; //the channels to list; without it, the agent channels (agent-app, on-behalf-of and api-key). browser is the user\'s own sign-in, as the website uses. (optional) (default to undefined)
let page: number; // (optional) (default to undefined)
let pageSize: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.agentActivityGet(
    recordType,
    recordId,
    pushId,
    channel,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **recordType** | [**string**] | the record\&#39;s collection, as in its path (e.g. projects, studies) | (optional) defaults to undefined|
| **recordId** | **Array&lt;string&gt;** | one or more record ids | (optional) defaults to undefined|
| **pushId** | [**string**] | the Neurostore-Push header the writes carried | (optional) defaults to undefined|
| **channel** | **Array<&#39;agent-app&#39; &#124; &#39;on-behalf-of&#39; &#124; &#39;api-key&#39; &#124; &#39;browser&#39;>** | the channels to list; without it, the agent channels (agent-app, on-behalf-of and api-key). browser is the user\&#39;s own sign-in, as the website uses. | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to undefined|
| **pageSize** | [**number**] |  | (optional) defaults to undefined|


### Return type

**AgentActivityList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **agentActivitySummariesGet**
> AgentActivitySummaryList agentActivitySummariesGet()

For each given record an agent or API key has written, the number of writes and pushes and the first and last write: when, the channel and the declared agent and tool. Browser writes are not counted, and records no agent wrote are left out. Readable without signing in.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let recordType: string; // (default to undefined)
let recordId: Array<string>; // (default to undefined)

const { status, data } = await apiInstance.agentActivitySummariesGet(
    recordType,
    recordId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **recordType** | [**string**] |  | defaults to undefined|
| **recordId** | **Array&lt;string&gt;** |  | defaults to undefined|


### Return type

**AgentActivitySummaryList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysesGet**
> AnalysisList analysesGet()

List all analyses performed across studies.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let study: string; //Filter tables by study id (optional) (default to undefined)
let role: string; //Only analyses with this coordinate role, a value of study_schema\'s `CoordinateRole` (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/analysis_enums.yaml), such as `result` or `anchor`; any other value is refused. On the studies list, only studies with such an analysis. `result` also matches an analysis with no role (one from before roles, or one added through the API), except a set the study_schema ingester wrote to the pipeline\'s versions with no role, which matches no value. Without `role`, analyses of every role are listed. (optional) (default to undefined)
let name: string; //search the name field for a term (optional) (default to undefined)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.analysesGet(
    dataSources,
    sort,
    page,
    desc,
    pageSize,
    paginate,
    study,
    role,
    name,
    nested,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **study** | [**string**] | Filter tables by study id | (optional) defaults to undefined|
| **role** | [**string**] | Only analyses with this coordinate role, a value of study_schema\&#39;s &#x60;CoordinateRole&#x60; (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/analysis_enums.yaml), such as &#x60;result&#x60; or &#x60;anchor&#x60;; any other value is refused. On the studies list, only studies with such an analysis. &#x60;result&#x60; also matches an analysis with no role (one from before roles, or one added through the API), except a set the study_schema ingester wrote to the pipeline\&#39;s versions with no role, which matches no value. Without &#x60;role&#x60;, analyses of every role are listed. | (optional) defaults to undefined|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**AnalysisList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysesIdDelete**
> analysesIdDelete()

delete an analysis

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.analysesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysesIdGet**
> AnalysisReturn analysesIdGet()

Information pertaining to a particular analysis within a study.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.analysesIdGet(
    id,
    dataSources,
    nested,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**AnalysisReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysesIdPut**
> AnalysisReturn analysesIdPut()

Update an existing analysis.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    AnalysisRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let analysisRequest: AnalysisRequest; // (optional)

const { status, data } = await apiInstance.analysesIdPut(
    id,
    analysisRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **analysisRequest** | **AnalysisRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**AnalysisReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysesPost**
> AnalysisReturn analysesPost()

create an analysis

### Example

```typescript
import {
    StoreApi,
    Configuration,
    AnalysisRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let analysisRequest: AnalysisRequest; // (optional)

const { status, data } = await apiInstance.analysesPost(
    analysisRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **analysisRequest** | **AnalysisRequest**|  | |


### Return type

**AnalysisReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysisQueriesPost**
> AnalysisQueryResult analysisQueriesPost()

Runs a query over each pipeline analysis\'s features, read from its paper\'s latest extraction record. Every criterion is optional and criteria combine with AND; a list means any of its values, and `or` takes sub-queries. Text criteria match whole words, case-insensitively, with `*` for any run of characters and `?` for one; a pattern needs three consecutive letters or digits. A normalized criterion (medical_condition, task) takes `ids`, the terms a normalizer mapped the record\'s wording to, which match their descendants (a task family its tasks) unless `descendants` is false, and `text`, a pattern over the wording and the terms\' labels; either may match. The contrast\'s identity key (`contrast.key`, study_schema\'s `contrast_identity`: kind, measure, task, baseline type and direction) takes ids only, with no hierarchy. `contrast.kind` and `contrast.direction` are filters on the contrast\'s normalized kind and direction. `when_unmapped` decides the analyses whose record states the feature but maps none of it, excluded by default; a healthy group\'s condition, or a value read as an absence, is silent. An analysis whose record is silent on a criterion does not match it unless the criterion says `when_silent: include`. Nothing is stored. The results are the studies with a selected analysis, a page at a time as on the list endpoints (all of them with `paginate: false`), each with as much as `detail` asks for: its selected analyses, how each matched every normalized criterion, and their features; with `funnel` the response also says what each criterion dropped. An analysis has a row of features for each extraction-record analysis that lists its coordinate sets (usually one, so usually one item in `features`). It matches when any of its rows matches every criterion, and counts once in `analysis_count`, the funnel and the term counts; its `features` list an item for each of its rows. `base_study_ids` or `study_ids` restrict everything to those papers or studies, so an empty query with them returns their analyses\' features. 

### Example

```typescript
import {
    StoreApi,
    Configuration,
    AnalysisQueryRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let analysisQueryRequest: AnalysisQueryRequest; // (optional)

const { status, data } = await apiInstance.analysisQueriesPost(
    analysisQueryRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **analysisQueryRequest** | **AnalysisQueryRequest**|  | |


### Return type

**AnalysisQueryResult**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The selected analyses, and what each criterion dropped |  -  |
|**400** | The query is not valid. Field error codes: UNKNOWN_FIELD, INVALID_VALUE, MISSING_VALUE, and PATTERN_TOO_BROAD for a text pattern without three consecutive letters or digits.  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **analysisTermsGet**
> AnalysisTermList analysisTermsGet()

Each value of one field across the pipeline analyses\' features, with its label, parent, children and synonyms and how many analyses and papers carry it, most common first. 

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let field: 'medical_condition' | 'task' | 'contrast_key' | 'contrast_kind' | 'contrast_baseline_type' | 'contrast_direction' | 'arm_kind' | 'contrast_positive_facet' | 'contrast_negative_facet' | 'contrast_held_facet' | 'species' | 'spatial_scope' | 'measure_type' | 'measure_family' | 'details_type' | 'allocation' | 'assignment_structure' | 'blinding' | 'groups.handedness' | 'inference_settings.correction_scope' | 'acquisitions.modality' | 'model_estimation.terms.type' | 'effect.statistic.family' | 'details.connectivity_method' | 'details.inference_target' | 'regions.region_type' | 'regions.definition_method' | 'coordinate_sets.role' | 'coordinate_sets.result_kind' | 'coordinate_sets.anchor_kind' | 'tasks.stimulus_modality' | 'tasks.response_modality' | 'tasks.design_type' | 'task_family'; // (default to undefined)
let search: string; //Keep the values whose id, label or a synonym contains this text, case-insensitively.  (optional) (default to undefined)
let parent: string; //Keep the values directly under this term. (optional) (default to undefined)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.analysisTermsGet(
    field,
    search,
    parent,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **field** | [**&#39;medical_condition&#39; | &#39;task&#39; | &#39;contrast_key&#39; | &#39;contrast_kind&#39; | &#39;contrast_baseline_type&#39; | &#39;contrast_direction&#39; | &#39;arm_kind&#39; | &#39;contrast_positive_facet&#39; | &#39;contrast_negative_facet&#39; | &#39;contrast_held_facet&#39; | &#39;species&#39; | &#39;spatial_scope&#39; | &#39;measure_type&#39; | &#39;measure_family&#39; | &#39;details_type&#39; | &#39;allocation&#39; | &#39;assignment_structure&#39; | &#39;blinding&#39; | &#39;groups.handedness&#39; | &#39;inference_settings.correction_scope&#39; | &#39;acquisitions.modality&#39; | &#39;model_estimation.terms.type&#39; | &#39;effect.statistic.family&#39; | &#39;details.connectivity_method&#39; | &#39;details.inference_target&#39; | &#39;regions.region_type&#39; | &#39;regions.definition_method&#39; | &#39;coordinate_sets.role&#39; | &#39;coordinate_sets.result_kind&#39; | &#39;coordinate_sets.anchor_kind&#39; | &#39;tasks.stimulus_modality&#39; | &#39;tasks.response_modality&#39; | &#39;tasks.design_type&#39; | &#39;task_family&#39;**]**Array<&#39;medical_condition&#39; &#124; &#39;task&#39; &#124; &#39;contrast_key&#39; &#124; &#39;contrast_kind&#39; &#124; &#39;contrast_baseline_type&#39; &#124; &#39;contrast_direction&#39; &#124; &#39;arm_kind&#39; &#124; &#39;contrast_positive_facet&#39; &#124; &#39;contrast_negative_facet&#39; &#124; &#39;contrast_held_facet&#39; &#124; &#39;species&#39; &#124; &#39;spatial_scope&#39; &#124; &#39;measure_type&#39; &#124; &#39;measure_family&#39; &#124; &#39;details_type&#39; &#124; &#39;allocation&#39; &#124; &#39;assignment_structure&#39; &#124; &#39;blinding&#39; &#124; &#39;groups.handedness&#39; &#124; &#39;inference_settings.correction_scope&#39; &#124; &#39;acquisitions.modality&#39; &#124; &#39;model_estimation.terms.type&#39; &#124; &#39;effect.statistic.family&#39; &#124; &#39;details.connectivity_method&#39; &#124; &#39;details.inference_target&#39; &#124; &#39;regions.region_type&#39; &#124; &#39;regions.definition_method&#39; &#124; &#39;coordinate_sets.role&#39; &#124; &#39;coordinate_sets.result_kind&#39; &#124; &#39;coordinate_sets.anchor_kind&#39; &#124; &#39;tasks.stimulus_modality&#39; &#124; &#39;tasks.response_modality&#39; &#124; &#39;tasks.design_type&#39; &#124; &#39;task_family&#39;>** |  | defaults to undefined|
| **search** | [**string**] | Keep the values whose id, label or a synonym contains this text, case-insensitively.  | (optional) defaults to undefined|
| **parent** | [**string**] | Keep the values directly under this term. | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AnalysisTermList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The field\&#39;s values |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationAnalysesGet**
> NoteCollectionList annotationAnalysesGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.annotationAnalysesGet(
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**NoteCollectionList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**2XX** | Success |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationAnalysesIdGet**
> NoteCollectionReturn annotationAnalysesIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.annotationAnalysesIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**NoteCollectionReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationAnalysesIdPut**
> NoteCollectionReturn annotationAnalysesIdPut()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    NoteCollectionRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let noteCollectionRequest: NoteCollectionRequest; // (optional)

const { status, data } = await apiInstance.annotationAnalysesIdPut(
    id,
    noteCollectionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **noteCollectionRequest** | **NoteCollectionRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**NoteCollectionReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationAnalysesPost**
> Array<NoteCollectionReturn> annotationAnalysesPost()

This endpoint does not allow for creation, only modification of existing annotation-analyses. If you wish to create an annotation-analysis, post to the annotations endpoint and/or add the analysis to the appropriate study in the studyset, and the annotation-analysis will be created automatically. 

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let noteCollectionRequest: Array<NoteCollectionRequest>; // (optional)

const { status, data } = await apiInstance.annotationAnalysesPost(
    noteCollectionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **noteCollectionRequest** | **Array<NoteCollectionRequest>**|  | |


### Return type

**Array<NoteCollectionReturn>**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationsGet**
> AnnotationList annotationsGet()

get annotations for an available studyset

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let studysetId: string; //see all annotations connected to this studyset (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.annotationsGet(
    studysetId,
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studysetId** | [**string**] | see all annotations connected to this studyset | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**AnnotationList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationsIdDelete**
> annotationsIdDelete()

delete annotation

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.annotationsIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationsIdGet**
> AnnotationReturn annotationsIdGet()

get an individual annotation

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let _export: boolean; //return endpoint data in consumable/readable format (optional) (default to undefined)

const { status, data } = await apiInstance.annotationsIdGet(
    id,
    _export
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **_export** | [**boolean**] | return endpoint data in consumable/readable format | (optional) defaults to undefined|


### Return type

**AnnotationReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationsIdPut**
> AnnotationReturn annotationsIdPut()

edit an existing annotation

### Example

```typescript
import {
    StoreApi,
    Configuration,
    AnnotationRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let annotationRequest: AnnotationRequest; // (optional)

const { status, data } = await apiInstance.annotationsIdPut(
    id,
    annotationRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationRequest** | **AnnotationRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**AnnotationReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotationsPost**
> AnnotationReturn annotationsPost()

Create an annotation

### Example

```typescript
import {
    StoreApi,
    Configuration,
    AnnotationRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let source: 'neurostore' | 'neurovault' | 'pubmed' | 'neurosynth' | 'neuroquery' | 'pubget'; //the source of the resource you would like to filter/copy from (optional) (default to 'neurostore')
let sourceId: string; //id of the resource you are either filtering/copying on (optional) (default to undefined)
let annotationRequest: AnnotationRequest; // (optional)

const { status, data } = await apiInstance.annotationsPost(
    source,
    sourceId,
    annotationRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationRequest** | **AnnotationRequest**|  | |
| **source** | [**&#39;neurostore&#39; | &#39;neurovault&#39; | &#39;pubmed&#39; | &#39;neurosynth&#39; | &#39;neuroquery&#39; | &#39;pubget&#39;**]**Array<&#39;neurostore&#39; &#124; &#39;neurovault&#39; &#124; &#39;pubmed&#39; &#124; &#39;neurosynth&#39; &#124; &#39;neuroquery&#39; &#124; &#39;pubget&#39;>** | the source of the resource you would like to filter/copy from | (optional) defaults to 'neurostore'|
| **sourceId** | [**string**] | id of the resource you are either filtering/copying on | (optional) defaults to undefined|


### Return type

**AnnotationReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **apiKeysGet**
> ApiKeyList apiKeysGet()

List the caller\'s API keys, revoked ones included. Requires a login token, not an API key.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

const { status, data } = await apiInstance.apiKeysGet();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**ApiKeyList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **apiKeysIdDelete**
> apiKeysIdDelete()

Revoke one of the caller\'s API keys. Requires a login token, not an API key.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.apiKeysIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Revoked |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **apiKeysIntrospectGet**
> ApiKeyIntrospection apiKeysIntrospectGet()

Return the owner and scopes of the API key sent as the bearer token.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

const { status, data } = await apiInstance.apiKeysIntrospectGet();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**ApiKeyIntrospection**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **apiKeysPost**
> ApiKeyCreated apiKeysPost()

Create an API key that works on Neurostore and Neurosynth Compose until it is revoked. The key is returned only in this response. Requires a login token, not an API key.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    ApiKeyRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let apiKeyRequest: ApiKeyRequest; // (optional)

const { status, data } = await apiInstance.apiKeysPost(
    apiKeyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **apiKeyRequest** | **ApiKeyRequest**|  | |


### Return type

**ApiKeyCreated**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **baseStudiesGet**
> BaseStudyList baseStudiesGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let yearMin: number; //Minimum publication year (inclusive) for study search (optional) (default to undefined)
let x: number; //X coordinate for spatial query (requires y, z, and radius) (optional) (default to undefined)
let y: number; //Y coordinate for spatial query (requires x, z, and radius) (optional) (default to undefined)
let z: number; //Z coordinate for spatial query (requires x, y, and radius) (optional) (default to undefined)
let radius: number; //Radius for spatial query (requires x, y, and z) (optional) (default to undefined)
let yearMax: number; //Maximum publication year (inclusive) for study search (optional) (default to undefined)
let modality: Array<string>; //Only papers acquired by any of these modalities: the modalities their extraction record states, else those their methods section names. A paper with several modalities matches each of them. The values are study_schema\'s `Modality` (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/acquisition.yaml), spelled as it spells them (`fMRI`, `MRI`, `PET`, `other`, ...); any other value is refused. A value also matches the values whose `is_a` names it, so `MRI` matches `fMRI`, `sMRI`, `dMRI` and `MRS` too, and a refined value matches only itself. (optional) (default to undefined)
let featureFilter: Array<string>; //Filter studies by feature content. Format: \"PipelineName[:version]:field_path=value\". Examples:   - \"TestPipeline:1.0.0:predictions.age_mean>20\" (specific version)   - \"TestPipeline:groups.diagnosis=ADHD\" (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let pipelineConfig: Array<string>; //Filter studies by pipeline config content. Format: \"PipelineName[:version]:config_path=value\". Examples:   - \"TestPipeline:1.0.0:settings.min_age=20\" (specific version)   - \"TestPipeline:model.type=linear\" (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let featureDisplay: string; //display features from pipelines (optional) (default to undefined)
let semanticSearch: string; //Semantic search query string (optional) (default to undefined)
let pipelineConfigId: string; //Pipeline configuration identifier to filter studies (optional) (default to undefined)
let distanceThreshold: number; //Distance threshold for semantic search (default 0.5) (optional) (default to undefined)
let overallCap: number; //Maximum number of overall results to return (default 3000) (optional) (default to undefined)
let featureFlatten: boolean; // (optional) (default to undefined)
let search: string; //Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading `-` and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. (optional) (default to undefined)
let searchFullText: boolean; //Also match `search` against the paper\'s preferred full text, the copy its `fulltext_id` names (other copies are not searched): each word may match the title, the abstract or that text, and a quoted phrase must sit within one of them. Without it a search matches titles and abstracts only. A match in a title counts most, then one in an abstract, then one in the text, so records found only in the text usually rank below the others; that order is not guaranteed. (optional) (default to false)
let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)
let authors: string; //search authors (optional) (default to undefined)
let level: 'group' | 'meta'; //select between studies with group results or meta results (optional) (default to 'group')
let dataType: 'coordinate' | 'image' | 'both'; //whether searching for studies that contain coordinates, images, or both (optional) (default to undefined)
let mapType: 'z' | 't' | 'beta_variance' | 'any'; //filter by stored map-type flags (optional) (default to undefined)
let isOa: boolean; // (optional) (default to undefined)
let publication: string; //search for papers from a particular journal (optional) (default to undefined)
let journalId: string; //only papers neurostore identified as appearing in this journal (optional) (default to undefined)
let pmid: string; //search for particular pmid (optional) (default to undefined)
let doi: string; //search for study with specific doi (optional) (default to undefined)
let neurovaultId: string; //search for study with specific neurovault id (optional) (default to undefined)
let flat: boolean; //do not return any embedded relationships. When set, it is incompatible with nested.  (optional) (default to undefined)
let info: boolean; //show additional for endpoint-object relationships without being fully nested. Incompatible with nested (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.baseStudiesGet(
    dataSources,
    nested,
    yearMin,
    x,
    y,
    z,
    radius,
    yearMax,
    modality,
    featureFilter,
    pipelineConfig,
    featureDisplay,
    semanticSearch,
    pipelineConfigId,
    distanceThreshold,
    overallCap,
    featureFlatten,
    search,
    searchFullText,
    sort,
    page,
    desc,
    pageSize,
    name,
    description,
    authors,
    level,
    dataType,
    mapType,
    isOa,
    publication,
    journalId,
    pmid,
    doi,
    neurovaultId,
    flat,
    info,
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **yearMin** | [**number**] | Minimum publication year (inclusive) for study search | (optional) defaults to undefined|
| **x** | [**number**] | X coordinate for spatial query (requires y, z, and radius) | (optional) defaults to undefined|
| **y** | [**number**] | Y coordinate for spatial query (requires x, z, and radius) | (optional) defaults to undefined|
| **z** | [**number**] | Z coordinate for spatial query (requires x, y, and radius) | (optional) defaults to undefined|
| **radius** | [**number**] | Radius for spatial query (requires x, y, and z) | (optional) defaults to undefined|
| **yearMax** | [**number**] | Maximum publication year (inclusive) for study search | (optional) defaults to undefined|
| **modality** | **Array&lt;string&gt;** | Only papers acquired by any of these modalities: the modalities their extraction record states, else those their methods section names. A paper with several modalities matches each of them. The values are study_schema\&#39;s &#x60;Modality&#x60; (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/acquisition.yaml), spelled as it spells them (&#x60;fMRI&#x60;, &#x60;MRI&#x60;, &#x60;PET&#x60;, &#x60;other&#x60;, ...); any other value is refused. A value also matches the values whose &#x60;is_a&#x60; names it, so &#x60;MRI&#x60; matches &#x60;fMRI&#x60;, &#x60;sMRI&#x60;, &#x60;dMRI&#x60; and &#x60;MRS&#x60; too, and a refined value matches only itself. | (optional) defaults to undefined|
| **featureFilter** | **Array&lt;string&gt;** | Filter studies by feature content. Format: \&quot;PipelineName[:version]:field_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:predictions.age_mean&gt;20\&quot; (specific version)   - \&quot;TestPipeline:groups.diagnosis&#x3D;ADHD\&quot; (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **pipelineConfig** | **Array&lt;string&gt;** | Filter studies by pipeline config content. Format: \&quot;PipelineName[:version]:config_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:settings.min_age&#x3D;20\&quot; (specific version)   - \&quot;TestPipeline:model.type&#x3D;linear\&quot; (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **featureDisplay** | [**string**] | display features from pipelines | (optional) defaults to undefined|
| **semanticSearch** | [**string**] | Semantic search query string | (optional) defaults to undefined|
| **pipelineConfigId** | [**string**] | Pipeline configuration identifier to filter studies | (optional) defaults to undefined|
| **distanceThreshold** | [**number**] | Distance threshold for semantic search (default 0.5) | (optional) defaults to undefined|
| **overallCap** | [**number**] | Maximum number of overall results to return (default 3000) | (optional) defaults to undefined|
| **featureFlatten** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] | Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading &#x60;-&#x60; and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. | (optional) defaults to undefined|
| **searchFullText** | [**boolean**] | Also match &#x60;search&#x60; against the paper\&#39;s preferred full text, the copy its &#x60;fulltext_id&#x60; names (other copies are not searched): each word may match the title, the abstract or that text, and a quoted phrase must sit within one of them. Without it a search matches titles and abstracts only. A match in a title counts most, then one in an abstract, then one in the text, so records found only in the text usually rank below the others; that order is not guaranteed. | (optional) defaults to false|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|
| **authors** | [**string**] | search authors | (optional) defaults to undefined|
| **level** | [**&#39;group&#39; | &#39;meta&#39;**]**Array<&#39;group&#39; &#124; &#39;meta&#39;>** | select between studies with group results or meta results | (optional) defaults to 'group'|
| **dataType** | [**&#39;coordinate&#39; | &#39;image&#39; | &#39;both&#39;**]**Array<&#39;coordinate&#39; &#124; &#39;image&#39; &#124; &#39;both&#39;>** | whether searching for studies that contain coordinates, images, or both | (optional) defaults to undefined|
| **mapType** | [**&#39;z&#39; | &#39;t&#39; | &#39;beta_variance&#39; | &#39;any&#39;**]**Array<&#39;z&#39; &#124; &#39;t&#39; &#124; &#39;beta_variance&#39; &#124; &#39;any&#39;>** | filter by stored map-type flags | (optional) defaults to undefined|
| **isOa** | [**boolean**] |  | (optional) defaults to undefined|
| **publication** | [**string**] | search for papers from a particular journal | (optional) defaults to undefined|
| **journalId** | [**string**] | only papers neurostore identified as appearing in this journal | (optional) defaults to undefined|
| **pmid** | [**string**] | search for particular pmid | (optional) defaults to undefined|
| **doi** | [**string**] | search for study with specific doi | (optional) defaults to undefined|
| **neurovaultId** | [**string**] | search for study with specific neurovault id | (optional) defaults to undefined|
| **flat** | [**boolean**] | do not return any embedded relationships. When set, it is incompatible with nested.  | (optional) defaults to undefined|
| **info** | [**boolean**] | show additional for endpoint-object relationships without being fully nested. Incompatible with nested | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**BaseStudyList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**502** | The embedding service used by &#x60;semantic_search&#x60; is unreachable, failed, or answered unusably. |  -  |
|**503** | Semantic search is not configured on this server (no embedding credentials). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **baseStudiesIdDelete**
> BaseStudiesIdDelete200Response baseStudiesIdDelete()

Owner or admin. Refused while a paper loaded for review reads one of the base study\'s texts. 

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.baseStudiesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**BaseStudiesIdDelete200Response**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**401** | Unauthorized |  -  |
|**403** | Forbidden |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |
|**409** | The base study has papers loaded for review |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **baseStudiesIdGet**
> BaseStudyReturn baseStudiesIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let flat: boolean; //do not return any embedded relationships. When set, it is incompatible with nested.  (optional) (default to undefined)
let info: boolean; //show additional for endpoint-object relationships without being fully nested. Incompatible with nested (optional) (default to undefined)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)

const { status, data } = await apiInstance.baseStudiesIdGet(
    id,
    dataSources,
    flat,
    info,
    nested
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **flat** | [**boolean**] | do not return any embedded relationships. When set, it is incompatible with nested.  | (optional) defaults to undefined|
| **info** | [**boolean**] | show additional for endpoint-object relationships without being fully nested. Incompatible with nested | (optional) defaults to undefined|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|


### Return type

**BaseStudyReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **baseStudiesIdPut**
> BaseStudyReturn baseStudiesIdPut()

The edit is taken as it is. The preprint and alternative identifier lists are added to, never removed from; a changed `doi`, `pmid` or `pmcid` replaces the stored one, which the base study then no longer holds. An identifier another base study holds stays with that base study, and the pair is recorded as a merge candidate: a PUT is not refused for it. 

### Example

```typescript
import {
    StoreApi,
    Configuration,
    BaseStudy
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let baseStudy: BaseStudy; // (optional)

const { status, data } = await apiInstance.baseStudiesIdPut(
    id,
    baseStudy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **baseStudy** | **BaseStudy**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**BaseStudyReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **baseStudiesPost**
> BaseStudiesPost200Response baseStudiesPost()

Creates a base study, or returns the active base study one or more of the posted identifiers (any bucket) already belong to, adding the identifiers it lacks. When the identifiers belong to several active base studies the one holding the strongest (version of record doi, pmid, pmcid, then a preprint\'s, then an alternative; the oldest on a tie) is returned, identifiers another base study holds are not taken, and the base studies are recorded as merge candidates. A POST is not refused for this. A single object is resolved like a list, and a new base study (one object or a list) is created with its first version, owned by the caller. Identifiers are returned normalized: DOIs in lower case, PMCIDs as `PMC` and digits. 

### Example

```typescript
import {
    StoreApi,
    Configuration,
    BaseStudiesPostRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let baseStudiesPostRequest: BaseStudiesPostRequest; // (optional)

const { status, data } = await apiInstance.baseStudiesPost(
    baseStudiesPostRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **baseStudiesPostRequest** | **BaseStudiesPostRequest**|  | |


### Return type

**BaseStudiesPost200Response**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **conditionsGet**
> ConditionList conditionsGet()

Get all conditions

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)

const { status, data } = await apiInstance.conditionsGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    name,
    description
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|


### Return type

**ConditionList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **conditionsIdDelete**
> conditionsIdDelete()

delete a condition

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.conditionsIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **conditionsIdGet**
> ConditionReturn conditionsIdGet()

Retrieve a condition (e.g., 2-back) that can be used in contrasts (e.g., 2-back - 1-back)

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.conditionsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**ConditionReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **conditionsIdPut**
> ConditionReturn conditionsIdPut()

update a condition

### Example

```typescript
import {
    StoreApi,
    Configuration,
    ConditionRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let conditionRequest: ConditionRequest; // (optional)

const { status, data } = await apiInstance.conditionsIdPut(
    id,
    conditionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **conditionRequest** | **ConditionRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**ConditionReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **conditionsPost**
> ConditionReturn conditionsPost()

Create a condition

### Example

```typescript
import {
    StoreApi,
    Configuration,
    ConditionRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let conditionRequest: ConditionRequest; // (optional)

const { status, data } = await apiInstance.conditionsPost(
    conditionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **conditionRequest** | **ConditionRequest**|  | |


### Return type

**ConditionReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataSourcesGet**
> DataSourceList dataSourcesGet()

List the named studies (cohorts), consortia and repositories a paper\'s data can come from.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)
let kind: 'study' | 'consortium' | 'repository'; //only data sources of this kind (optional) (default to undefined)

const { status, data } = await apiInstance.dataSourcesGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    name,
    description,
    kind
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|
| **kind** | [**&#39;study&#39; | &#39;consortium&#39; | &#39;repository&#39;**]**Array<&#39;study&#39; &#124; &#39;consortium&#39; &#124; &#39;repository&#39;>** | only data sources of this kind | (optional) defaults to undefined|


### Return type

**DataSourceList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataSourcesIdDelete**
> dataSourcesIdDelete()

Delete a data source and its analysis links. Admins only.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.dataSourcesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**403** | Only an admin can change data sources. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataSourcesIdGet**
> DataSourceReturn dataSourcesIdGet()

Retrieve a data source.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.dataSourcesIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**DataSourceReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataSourcesIdPut**
> DataSourceReturn dataSourcesIdPut()

Update a data source; its id cannot change. Admins only.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    DataSourceRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let dataSourceRequest: DataSourceRequest; // (optional)

const { status, data } = await apiInstance.dataSourcesIdPut(
    id,
    dataSourceRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataSourceRequest** | **DataSourceRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**DataSourceReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**403** | Only an admin can change data sources. |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataSourcesPost**
> DataSourceReturn dataSourcesPost()

Create a data source under the id given in the body. Admins only.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    DataSourceRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let dataSourceRequest: DataSourceRequest; // (optional)

const { status, data } = await apiInstance.dataSourcesPost(
    dataSourceRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataSourceRequest** | **DataSourceRequest**|  | |


### Return type

**DataSourceReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**403** | Only an admin can change data sources. |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fulltextsGet**
> FulltextList fulltextsGet()

List the full texts ingestion stored, each the text of one copy of a paper, for the papers the caller may see. A list never carries text: `redistributable` says whether GET /fulltexts/{id} returns it.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let baseStudyId: string; //the full texts of this base study (optional) (default to undefined)
let source: string; //only full texts from this ingestion source (`pubget`, `elsevier`, ...) (optional) (default to undefined)
let license: string; //only full texts whose copy has this licence (optional) (default to undefined)

const { status, data } = await apiInstance.fulltextsGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    baseStudyId,
    source,
    license
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **baseStudyId** | [**string**] | the full texts of this base study | (optional) defaults to undefined|
| **source** | [**string**] | only full texts from this ingestion source (&#x60;pubget&#x60;, &#x60;elsevier&#x60;, ...) | (optional) defaults to undefined|
| **license** | [**string**] | only full texts whose copy has this licence | (optional) defaults to undefined|


### Return type

**FulltextList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fulltextsIdGet**
> FulltextReturn fulltextsIdGet()

Retrieve a full text: its provenance always, and its text only when the copy it was read from may be passed on (a Creative Commons, CC0 or public-domain licence stated by a named source, in a copy obtained publicly). Otherwise `text` is null and `text_withheld` says why and where the paper can be read.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.fulltextsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**FulltextReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | No full text has this id, or its paper is not visible to the caller. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **imagesGet**
> ImageList imagesGet()

Retrieve and list images.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let filename: string; //search filename field (optional) (default to undefined)
let study: string; //Filter images by study id (optional) (default to undefined)
let analysisName: string; //search analysis_name field (optional) (default to undefined)
let valueType: string; //search value_type field (optional) (default to undefined)
let space: string; //search space field (optional) (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.imagesGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    filename,
    study,
    analysisName,
    valueType,
    space,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **filename** | [**string**] | search filename field | (optional) defaults to undefined|
| **study** | [**string**] | Filter images by study id | (optional) defaults to undefined|
| **analysisName** | [**string**] | search analysis_name field | (optional) defaults to undefined|
| **valueType** | [**string**] | search value_type field | (optional) defaults to undefined|
| **space** | [**string**] | search space field | (optional) defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**ImageList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **imagesIdDelete**
> imagesIdDelete()

delete an image

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.imagesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **imagesIdGet**
> ImageReturn imagesIdGet()

Retrieve information about a particular image from an analysis.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.imagesIdGet(
    id,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**ImageReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **imagesIdPut**
> ImageReturn imagesIdPut()

Update a specific image.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    ImageRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let imageRequest: ImageRequest; // (optional)

const { status, data } = await apiInstance.imagesIdPut(
    id,
    imageRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **imageRequest** | **ImageRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**ImageReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **imagesPost**
> ImageReturn imagesPost()

Create an image

### Example

```typescript
import {
    StoreApi,
    Configuration,
    ImageRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let imageRequest: ImageRequest; // (optional)

const { status, data } = await apiInstance.imagesPost(
    imageRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **imageRequest** | **ImageRequest**|  | |


### Return type

**ImageReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **journalsGet**
> JournalList journalsGet()

List the journals, preprint servers and conference series papers appeared in, each one OpenAlex source.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let title: string; //journals whose title contains this text (optional) (default to undefined)
let abbreviation: string; //journals whose abbreviation contains this text (optional) (default to undefined)
let issn: string; //the journal one of whose ISSNs (print or electronic) is this one (optional) (default to undefined)
let kind: JournalKind; //only journals of this kind (optional) (default to undefined)

const { status, data } = await apiInstance.journalsGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    title,
    abbreviation,
    issn,
    kind
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **title** | [**string**] | journals whose title contains this text | (optional) defaults to undefined|
| **abbreviation** | [**string**] | journals whose abbreviation contains this text | (optional) defaults to undefined|
| **issn** | [**string**] | the journal one of whose ISSNs (print or electronic) is this one | (optional) defaults to undefined|
| **kind** | **JournalKind** | only journals of this kind | (optional) defaults to undefined|


### Return type

**JournalList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **journalsIdGet**
> JournalReturn journalsIdGet()

Retrieve a journal.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.journalsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**JournalReturn**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | No journal has this id. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **neurostoreStudysetReleasesGet**
> NeurostoreStudysetReleasesGet200Response neurostoreStudysetReleasesGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

const { status, data } = await apiInstance.neurostoreStudysetReleasesGet();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**NeurostoreStudysetReleasesGet200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **neurostoreStudysetReleasesVersionDownloadGet**
> File neurostoreStudysetReleasesVersionDownloadGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let version: string; //nightly, latest, or a monthly release in YYYY-MM format. (default to undefined)

const { status, data } = await apiInstance.neurostoreStudysetReleasesVersionDownloadGet(
    version
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **version** | [**string**] | nightly, latest, or a monthly release in YYYY-MM format. | defaults to undefined|


### Return type

**File**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/gzip, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **neurostoreStudysetReleasesVersionGet**
> object neurostoreStudysetReleasesVersionGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let version: string; //nightly, latest, or a monthly release in YYYY-MM format. (default to undefined)

const { status, data } = await apiInstance.neurostoreStudysetReleasesVersionGet(
    version
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **version** | [**string**] | nightly, latest, or a monthly release in YYYY-MM format. | defaults to undefined|


### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineConfigsGet**
> PipelineConfigList pipelineConfigsGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipeline: Array<string>; //Filter configs by pipeline name (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let hasEmbeddings: boolean; //Filter configs as whether they have embeddings saved. (optional) (default to undefined)
let embeddingDimensions: number; //Filter configs by number of dimensions in the embeddings. (optional) (default to undefined)

const { status, data } = await apiInstance.pipelineConfigsGet(
    pipeline,
    paginate,
    hasEmbeddings,
    embeddingDimensions
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipeline** | **Array&lt;string&gt;** | Filter configs by pipeline name | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **hasEmbeddings** | [**boolean**] | Filter configs as whether they have embeddings saved. | (optional) defaults to undefined|
| **embeddingDimensions** | [**number**] | Filter configs by number of dimensions in the embeddings. | (optional) defaults to undefined|


### Return type

**PipelineConfigList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineConfigsIdDelete**
> pipelineConfigsIdDelete()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pipelineConfigsIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineConfigsIdGet**
> PipelineConfig pipelineConfigsIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pipelineConfigsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**PipelineConfig**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineConfigsIdPut**
> pipelineConfigsIdPut()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    PipelineConfig
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let pipelineConfig: PipelineConfig; // (optional)

const { status, data } = await apiInstance.pipelineConfigsIdPut(
    id,
    pipelineConfig
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineConfig** | **PipelineConfig**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineConfigsPost**
> pipelineConfigsPost()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    PipelineConfig
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipelineConfig: PipelineConfig; // (optional)

const { status, data } = await apiInstance.pipelineConfigsPost(
    pipelineConfig
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineConfig** | **PipelineConfig**|  | |


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineEmbeddingsGet**
> PipelineEmbeddingList pipelineEmbeddingsGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.pipelineEmbeddingsGet(
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**PipelineEmbeddingList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineEmbeddingsIdGet**
> PipelineEmbedding pipelineEmbeddingsIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pipelineEmbeddingsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**PipelineEmbedding**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineStudyResultsGet**
> PipelineStudyResultList pipelineStudyResultsGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let featureFilter: Array<string>; //Filter results by feature content. Format: \"PipelineName[:version]:field_path=value\". Examples:   - \"TestPipeline:1.0.0:groups.diagnosis=ADHD\" (specific version)   - \"TestPipeline:groups.diagnosis=ADHD\" (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let featureFlatten: boolean; // (optional) (default to undefined)
let pipelineConfig: Array<string>; //Filter results by pipeline config content. Format: \"PipelineName[:version]:config_path=value\". Examples:   - \"TestPipeline:1.0.0:preprocessing.smoothing=8\" (specific version)   - \"TestPipeline:model.type=linear\" (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let featureDisplay: Array<string>; //Filter results by pipeline name and optionally version. Format: \"pipeline_name[:version]\". Examples:   - \"TestPipeline\" (all results from pipeline)   - \"TestPipeline:1.0.0\" (results from specific version) Multiple values can be provided to get results from multiple pipelines/versions.  (optional) (default to undefined)
let studyId: Array<string>; //Filter results by base study ID (optional) (default to undefined)
let parseId: Array<string>; //Filter results by coordinate parse: a stored parse (its own parse_id) and the extraction records read from it.  (optional) (default to undefined)
let version: string; //Filter results by pipeline config version (optional) (default to undefined)

const { status, data } = await apiInstance.pipelineStudyResultsGet(
    paginate,
    featureFilter,
    featureFlatten,
    pipelineConfig,
    featureDisplay,
    studyId,
    parseId,
    version
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **featureFilter** | **Array&lt;string&gt;** | Filter results by feature content. Format: \&quot;PipelineName[:version]:field_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:groups.diagnosis&#x3D;ADHD\&quot; (specific version)   - \&quot;TestPipeline:groups.diagnosis&#x3D;ADHD\&quot; (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **featureFlatten** | [**boolean**] |  | (optional) defaults to undefined|
| **pipelineConfig** | **Array&lt;string&gt;** | Filter results by pipeline config content. Format: \&quot;PipelineName[:version]:config_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:preprocessing.smoothing&#x3D;8\&quot; (specific version)   - \&quot;TestPipeline:model.type&#x3D;linear\&quot; (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **featureDisplay** | **Array&lt;string&gt;** | Filter results by pipeline name and optionally version. Format: \&quot;pipeline_name[:version]\&quot;. Examples:   - \&quot;TestPipeline\&quot; (all results from pipeline)   - \&quot;TestPipeline:1.0.0\&quot; (results from specific version) Multiple values can be provided to get results from multiple pipelines/versions.  | (optional) defaults to undefined|
| **studyId** | **Array&lt;string&gt;** | Filter results by base study ID | (optional) defaults to undefined|
| **parseId** | **Array&lt;string&gt;** | Filter results by coordinate parse: a stored parse (its own parse_id) and the extraction records read from it.  | (optional) defaults to undefined|
| **version** | [**string**] | Filter results by pipeline config version | (optional) defaults to undefined|


### Return type

**PipelineStudyResultList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineStudyResultsPipelineStudyResultIdDelete**
> pipelineStudyResultsPipelineStudyResultIdDelete()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipelineStudyResultId: string; // (default to undefined)

const { status, data } = await apiInstance.pipelineStudyResultsPipelineStudyResultIdDelete(
    pipelineStudyResultId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineStudyResultId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineStudyResultsPipelineStudyResultIdGet**
> PipelineStudyResult pipelineStudyResultsPipelineStudyResultIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipelineStudyResultId: string; // (default to undefined)

const { status, data } = await apiInstance.pipelineStudyResultsPipelineStudyResultIdGet(
    pipelineStudyResultId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineStudyResultId** | [**string**] |  | defaults to undefined|


### Return type

**PipelineStudyResult**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineStudyResultsPipelineStudyResultIdPut**
> pipelineStudyResultsPipelineStudyResultIdPut()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    PipelineStudyResult
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipelineStudyResultId: string; // (default to undefined)
let pipelineStudyResult: PipelineStudyResult; // (optional)

const { status, data } = await apiInstance.pipelineStudyResultsPipelineStudyResultIdPut(
    pipelineStudyResultId,
    pipelineStudyResult
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineStudyResult** | **PipelineStudyResult**|  | |
| **pipelineStudyResultId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelineStudyResultsPost**
> PipelineStudyResultList pipelineStudyResultsPost()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    PipelineStudyResultPost
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let featureFilter: Array<string>; //Filter results by feature content. Format: \"PipelineName[:version]:field_path=value\". Examples:   - \"TestPipeline:1.0.0:groups.diagnosis=ADHD\" (specific version)   - \"TestPipeline:groups.diagnosis=ADHD\" (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let featureFlatten: boolean; // (optional) (default to undefined)
let pipelineConfig: Array<string>; //Filter results by pipeline config content. Format: \"PipelineName[:version]:config_path=value\". Examples:   - \"TestPipeline:1.0.0:preprocessing.smoothing=8\" (specific version)   - \"TestPipeline:model.type=linear\" (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with =, >, <, >=, <=.  (optional) (default to undefined)
let featureDisplay: Array<string>; //Filter results by pipeline name and optionally version. Format: \"pipeline_name[:version]\". Examples:   - \"TestPipeline\" (all results from pipeline)   - \"TestPipeline:1.0.0\" (results from specific version) Multiple values can be provided to get results from multiple pipelines/versions.  (optional) (default to undefined)
let studyId: Array<string>; //Filter results by base study ID (optional) (default to undefined)
let parseId: Array<string>; //Filter results by coordinate parse: a stored parse (its own parse_id) and the extraction records read from it.  (optional) (default to undefined)
let version: string; //Filter results by pipeline config version (optional) (default to undefined)
let pipelineStudyResultPost: PipelineStudyResultPost; // (optional)

const { status, data } = await apiInstance.pipelineStudyResultsPost(
    paginate,
    featureFilter,
    featureFlatten,
    pipelineConfig,
    featureDisplay,
    studyId,
    parseId,
    version,
    pipelineStudyResultPost
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipelineStudyResultPost** | **PipelineStudyResultPost**|  | |
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **featureFilter** | **Array&lt;string&gt;** | Filter results by feature content. Format: \&quot;PipelineName[:version]:field_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:groups.diagnosis&#x3D;ADHD\&quot; (specific version)   - \&quot;TestPipeline:groups.diagnosis&#x3D;ADHD\&quot; (latest version)  Field path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **featureFlatten** | [**boolean**] |  | (optional) defaults to undefined|
| **pipelineConfig** | **Array&lt;string&gt;** | Filter results by pipeline config content. Format: \&quot;PipelineName[:version]:config_path&#x3D;value\&quot;. Examples:   - \&quot;TestPipeline:1.0.0:preprocessing.smoothing&#x3D;8\&quot; (specific version)   - \&quot;TestPipeline:model.type&#x3D;linear\&quot; (latest version)  Config path supports array notation with [], regex search with ~, and comparisons with &#x3D;, &gt;, &lt;, &gt;&#x3D;, &lt;&#x3D;.  | (optional) defaults to undefined|
| **featureDisplay** | **Array&lt;string&gt;** | Filter results by pipeline name and optionally version. Format: \&quot;pipeline_name[:version]\&quot;. Examples:   - \&quot;TestPipeline\&quot; (all results from pipeline)   - \&quot;TestPipeline:1.0.0\&quot; (results from specific version) Multiple values can be provided to get results from multiple pipelines/versions.  | (optional) defaults to undefined|
| **studyId** | **Array&lt;string&gt;** | Filter results by base study ID | (optional) defaults to undefined|
| **parseId** | **Array&lt;string&gt;** | Filter results by coordinate parse: a stored parse (its own parse_id) and the extraction records read from it.  | (optional) defaults to undefined|
| **version** | [**string**] | Filter results by pipeline config version | (optional) defaults to undefined|


### Return type

**PipelineStudyResultList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |
|**200** | OK (search results) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelinesGet**
> PipelineList pipelinesGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.pipelinesGet(
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**PipelineList**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelinesIdDelete**
> pipelinesIdDelete()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pipelinesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelinesIdGet**
> Pipeline pipelinesIdGet()


### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pipelinesIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**Pipeline**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelinesIdPut**
> pipelinesIdPut()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    Pipeline
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let pipeline: Pipeline; // (optional)

const { status, data } = await apiInstance.pipelinesIdPut(
    id,
    pipeline
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipeline** | **Pipeline**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pipelinesPost**
> pipelinesPost()


### Example

```typescript
import {
    StoreApi,
    Configuration,
    Pipeline
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pipeline: Pipeline; // (optional)

const { status, data } = await apiInstance.pipelinesPost(
    pipeline
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pipeline** | **Pipeline**|  | |


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |
|**401** | Unauthorized - Authentication required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pointsGet**
> PointList pointsGet()

list points in database

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)

const { status, data } = await apiInstance.pointsGet(
    paginate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|


### Return type

**PointList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pointsIdDelete**
> pointsIdDelete()

delete a point

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pointsIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pointsIdGet**
> PointReturn pointsIdGet()

Information about a particular MRI coordinate

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.pointsIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**PointReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pointsIdPut**
> PointReturn pointsIdPut()

Update a particular MRI coordinate.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    PointRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let pointRequest: PointRequest; // (optional)

const { status, data } = await apiInstance.pointsIdPut(
    id,
    pointRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pointRequest** | **PointRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**PointReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pointsPost**
> PointReturn pointsPost()

add a point to an analysis

### Example

```typescript
import {
    StoreApi,
    Configuration,
    PointRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let pointRequest: PointRequest; // (optional)

const { status, data } = await apiInstance.pointsPost(
    pointRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pointRequest** | **PointRequest**|  | |


### Return type

**PointReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **queryDatasetGet**
> QueryResult queryDatasetGet()

A subset of Socrata\'s SoQL. Each parameter takes an expression over the dataset\'s columns: literals, `= != < <= > >= + -`, `AND OR NOT`, `IS [NOT] NULL`, `[NOT] IN (…)`, `BETWEEN … AND …`, `LIKE` and `starts_with(column, \'text\')`; the aggregates `count(*)`, `count(column)`, `count(distinct column)`, `sum`, `avg`, `min` and `max`; and `date_trunc_y`, `date_trunc_ym`, `date_extract_y`, `lower`, `upper`, `coalesce` and `case(condition, value, …)`. Nothing else compiles. A query whose planned cost exceeds the caller\'s limit is refused; an API key with `read` scope has a higher limit. 

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let dataset: string; //A dataset named by `GET /query/`. (default to undefined)
let $select: string; //Comma-separated expressions, each optionally `AS alias`; `*` for every column. (optional) (default to undefined)
let $where: string; //A condition over columns; no aggregates. (optional) (default to undefined)
let $group: string; //Comma-separated columns, expressions or `$select` aliases. (optional) (default to undefined)
let $having: string; //A condition over aggregates and `$select` aliases. (optional) (default to undefined)
let $order: string; //Comma-separated expressions or aliases, each optionally `ASC` or `DESC`. (optional) (default to undefined)
let $limit: number; // (optional) (default to 100)
let $offset: number; // (optional) (default to 0)
let $q: string; //Words to search for in titles and abstracts, as base-study search reads them; `base-studies` only. (optional) (default to undefined)

const { status, data } = await apiInstance.queryDatasetGet(
    dataset,
    $select,
    $where,
    $group,
    $having,
    $order,
    $limit,
    $offset,
    $q
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataset** | [**string**] | A dataset named by &#x60;GET /query/&#x60;. | defaults to undefined|
| **$select** | [**string**] | Comma-separated expressions, each optionally &#x60;AS alias&#x60;; &#x60;*&#x60; for every column. | (optional) defaults to undefined|
| **$where** | [**string**] | A condition over columns; no aggregates. | (optional) defaults to undefined|
| **$group** | [**string**] | Comma-separated columns, expressions or &#x60;$select&#x60; aliases. | (optional) defaults to undefined|
| **$having** | [**string**] | A condition over aggregates and &#x60;$select&#x60; aliases. | (optional) defaults to undefined|
| **$order** | [**string**] | Comma-separated expressions or aliases, each optionally &#x60;ASC&#x60; or &#x60;DESC&#x60;. | (optional) defaults to undefined|
| **$limit** | [**number**] |  | (optional) defaults to 100|
| **$offset** | [**number**] |  | (optional) defaults to 0|
| **$q** | [**string**] | Words to search for in titles and abstracts, as base-study search reads them; &#x60;base-studies&#x60; only. | (optional) defaults to undefined|


### Return type

**QueryResult**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The rows |  * ETag -  <br>  |
|**304** | Unchanged since the ETag sent in &#x60;If-None-Match&#x60; |  -  |
|**400** | The query does not parse, or names something outside the dataset |  -  |
|**422** | The query\&#39;s planned cost exceeds the caller\&#39;s limit, or it ran past the time limit |  -  |
|**503** | Too many queries are running; retry after the &#x60;Retry-After&#x60; header\&#39;s seconds |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **queryGet**
> QueryDatasetList queryGet()

Every dataset a public query can read, with its columns, their types, and whether each may be grouped and aggregated. A dataset holds public records only and is refreshed nightly; `refreshed_at` says when. 

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

const { status, data } = await apiInstance.queryGet();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**QueryDatasetList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The datasets |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studiesGet**
> StudyList studiesGet()

List studies

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let journalId: string; //only papers neurostore identified as appearing in this journal (optional) (default to undefined)
let search: string; //Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading `-` and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. (optional) (default to undefined)
let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)
let sourceId: string; //id of the resource you are either filtering/copying on (optional) (default to undefined)
let unique: any; //whether to list clones with originals (optional) (default to undefined)
let source: 'neurostore' | 'neurovault' | 'pubmed' | 'neurosynth' | 'neuroquery' | 'pubget'; //the source of the resource you would like to filter/copy from (optional) (default to 'neurostore')
let authors: string; //search authors (optional) (default to undefined)
let userId: string; //user id you want to filter by (optional) (default to undefined)
let dataType: 'coordinate' | 'image' | 'both'; //whether searching for studies that contain coordinates, images, or both (optional) (default to undefined)
let role: string; //Only analyses with this coordinate role, a value of study_schema\'s `CoordinateRole` (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/analysis_enums.yaml), such as `result` or `anchor`; any other value is refused. On the studies list, only studies with such an analysis. `result` also matches an analysis with no role (one from before roles, or one added through the API), except a set the study_schema ingester wrote to the pipeline\'s versions with no role, which matches no value. Without `role`, analyses of every role are listed. (optional) (default to undefined)
let mapType: 'z' | 't' | 'beta_variance' | 'any'; //filter by stored map-type flags (optional) (default to undefined)
let studysetOwner: string; //for all studies filter which studysets are listed based on who owns the studyset (optional) (default to undefined)
let level: 'group' | 'meta'; //select between studies with group results or meta results (optional) (default to 'group')
let pmid: string; //search for particular pmid (optional) (default to undefined)
let doi: string; //search for study with specific doi (optional) (default to undefined)
let flat: boolean; //do not return any embedded relationships. When set, it is incompatible with nested.  (optional) (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.studiesGet(
    dataSources,
    journalId,
    search,
    sort,
    page,
    desc,
    pageSize,
    paginate,
    nested,
    name,
    description,
    sourceId,
    unique,
    source,
    authors,
    userId,
    dataType,
    role,
    mapType,
    studysetOwner,
    level,
    pmid,
    doi,
    flat,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **journalId** | [**string**] | only papers neurostore identified as appearing in this journal | (optional) defaults to undefined|
| **search** | [**string**] | Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading &#x60;-&#x60; and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. | (optional) defaults to undefined|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|
| **sourceId** | [**string**] | id of the resource you are either filtering/copying on | (optional) defaults to undefined|
| **unique** | **any** | whether to list clones with originals | (optional) defaults to undefined|
| **source** | [**&#39;neurostore&#39; | &#39;neurovault&#39; | &#39;pubmed&#39; | &#39;neurosynth&#39; | &#39;neuroquery&#39; | &#39;pubget&#39;**]**Array<&#39;neurostore&#39; &#124; &#39;neurovault&#39; &#124; &#39;pubmed&#39; &#124; &#39;neurosynth&#39; &#124; &#39;neuroquery&#39; &#124; &#39;pubget&#39;>** | the source of the resource you would like to filter/copy from | (optional) defaults to 'neurostore'|
| **authors** | [**string**] | search authors | (optional) defaults to undefined|
| **userId** | [**string**] | user id you want to filter by | (optional) defaults to undefined|
| **dataType** | [**&#39;coordinate&#39; | &#39;image&#39; | &#39;both&#39;**]**Array<&#39;coordinate&#39; &#124; &#39;image&#39; &#124; &#39;both&#39;>** | whether searching for studies that contain coordinates, images, or both | (optional) defaults to undefined|
| **role** | [**string**] | Only analyses with this coordinate role, a value of study_schema\&#39;s &#x60;CoordinateRole&#x60; (https://github.com/neurostuff/study_schema/blob/main/src/study_schema/linkml/neuroimaging-study-storage/analysis_enums.yaml), such as &#x60;result&#x60; or &#x60;anchor&#x60;; any other value is refused. On the studies list, only studies with such an analysis. &#x60;result&#x60; also matches an analysis with no role (one from before roles, or one added through the API), except a set the study_schema ingester wrote to the pipeline\&#39;s versions with no role, which matches no value. Without &#x60;role&#x60;, analyses of every role are listed. | (optional) defaults to undefined|
| **mapType** | [**&#39;z&#39; | &#39;t&#39; | &#39;beta_variance&#39; | &#39;any&#39;**]**Array<&#39;z&#39; &#124; &#39;t&#39; &#124; &#39;beta_variance&#39; &#124; &#39;any&#39;>** | filter by stored map-type flags | (optional) defaults to undefined|
| **studysetOwner** | [**string**] | for all studies filter which studysets are listed based on who owns the studyset | (optional) defaults to undefined|
| **level** | [**&#39;group&#39; | &#39;meta&#39;**]**Array<&#39;group&#39; &#124; &#39;meta&#39;>** | select between studies with group results or meta results | (optional) defaults to 'group'|
| **pmid** | [**string**] | search for particular pmid | (optional) defaults to undefined|
| **doi** | [**string**] | search for study with specific doi | (optional) defaults to undefined|
| **flat** | [**boolean**] | do not return any embedded relationships. When set, it is incompatible with nested.  | (optional) defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**StudyList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studiesIdDelete**
> studiesIdDelete()

delete a study

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.studiesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studiesIdGet**
> StudyReturn studiesIdGet()

Get a study.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let dataSources: boolean; //include `data_sources`: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. (optional) (default to false)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let studysetOwner: string; //for all studies filter which studysets are listed based on who owns the studyset (optional) (default to undefined)
let flat: boolean; //do not return any embedded relationships. When set, it is incompatible with nested.  (optional) (default to undefined)
let imageMetadata: boolean; //include each image\'s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. (optional) (default to false)
let imageValueSummary: boolean; //include each image\'s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. (optional) (default to false)

const { status, data } = await apiInstance.studiesIdGet(
    id,
    dataSources,
    nested,
    studysetOwner,
    flat,
    imageMetadata,
    imageValueSummary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **dataSources** | [**boolean**] | include &#x60;data_sources&#x60;: on an analysis, the data sources linked to it; on a study or base study, those of all its analyses. Withheld by default. | (optional) defaults to false|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **studysetOwner** | [**string**] | for all studies filter which studysets are listed based on who owns the studyset | (optional) defaults to undefined|
| **flat** | [**boolean**] | do not return any embedded relationships. When set, it is incompatible with nested.  | (optional) defaults to undefined|
| **imageMetadata** | [**boolean**] | include each image\&#39;s source metadata (the payload it was ingested from). Withheld by default because it is large and unused by most clients; never present in studyset payloads. | (optional) defaults to false|
| **imageValueSummary** | [**boolean**] | include each image\&#39;s stored value summary (percentiles, spread, histogram, nan/zero/negative counts). Withheld by default; never present in studyset payloads. | (optional) defaults to false|


### Return type

**StudyReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Study Found |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studiesIdPut**
> StudyReturn studiesIdPut()

Update a study.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    StudyRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let studyRequest: StudyRequest; // (optional)

const { status, data } = await apiInstance.studiesIdPut(
    id,
    studyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studyRequest** | **StudyRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**StudyReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studiesPost**
> StudyReturn studiesPost()

Create a study

### Example

```typescript
import {
    StoreApi,
    Configuration,
    StudyRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let source: 'neurostore' | 'neurovault' | 'pubmed' | 'neurosynth' | 'neuroquery' | 'pubget'; //the source of the resource you would like to filter/copy from (optional) (default to 'neurostore')
let sourceId: string; //id of the resource you are either filtering/copying on (optional) (default to undefined)
let studyRequest: StudyRequest; // (optional)

const { status, data } = await apiInstance.studiesPost(
    source,
    sourceId,
    studyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studyRequest** | **StudyRequest**|  | |
| **source** | [**&#39;neurostore&#39; | &#39;neurovault&#39; | &#39;pubmed&#39; | &#39;neurosynth&#39; | &#39;neuroquery&#39; | &#39;pubget&#39;**]**Array<&#39;neurostore&#39; &#124; &#39;neurovault&#39; &#124; &#39;pubmed&#39; &#124; &#39;neurosynth&#39; &#124; &#39;neuroquery&#39; &#124; &#39;pubget&#39;>** | the source of the resource you would like to filter/copy from | (optional) defaults to 'neurostore'|
| **sourceId** | [**string**] | id of the resource you are either filtering/copying on | (optional) defaults to undefined|


### Return type

**StudyReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studySchemaUploadsPost**
> StudySchemaUploadSummary studySchemaUploadsPost()

Takes study_schema\'s CoordinateParse (alone, or as a revision with revision_of set) and/or an extraction record that read it. Analyses are keyed by the parse\'s content keys (study_schema\'s ParsedAnalysis.key, from the analysis\'s name, space and points) and stored as Analysis.source_id; a new version keeps the analyses it drops as non-public history; a revision\'s split and merge verdicts copy claims to the replacements (carried_from). The documents are validated against study_schema\'s JSON Schema by the service, not here. Admin only. This is a transaction rather than a resource: one upload is atomic across the study, its analyses and points, the claims and the history version it writes, so it either lands whole or not at all, which separate resource calls could not guarantee. The response\'s provenance names the stored run behind each part. 

### Example

```typescript
import {
    StoreApi,
    Configuration,
    StudySchemaUpload
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let studySchemaUpload: StudySchemaUpload; // (optional)

const { status, data } = await apiInstance.studySchemaUploadsPost(
    studySchemaUpload
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studySchemaUpload** | **StudySchemaUpload**|  | |


### Return type

**StudySchemaUploadSummary**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | What the upload changed |  -  |
|**400** | The body names no document, or cannot locate its base study. Field error codes: MISSING (parse_id for a record uploaded alone; base_study_id for a record without a parse), MISMATCH (parse_id differs from the uploaded parse\&#39;s), and an error on coordinate_parse/header/identifiers when a new paper has no doi, pmid or pmcid.  |  -  |
|**403** | Forbidden |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |
|**422** | Unprocessable. Field error codes: SCHEMA (a document fails study_schema\&#39;s JSON Schema), SCHEMA_VERSION (a document states a schema_version other than the one the service is pinned to; every upload of that version gets the same answer), TEXT_MISMATCH (text\&#39;s sha256 is not parsed_paper\&#39;s text_sha256, or text is sent without parsed_paper), KEY_MISMATCH (an analysis key is not the one its name, space and points give), DUPLICATE_KEY (two analyses of the parse have one key), NOT_CURRENT (a stored parse that is no longer current, or a revision of one), UNKNOWN_PARSE (a record\&#39;s parse_id or a revision\&#39;s revision_of is not stored for the paper), MISSING / UNKNOWN_KEY (a revision\&#39;s verdicts leave a key out, or name a replacement it does not hold), RUN_ID_REUSED (the run_id already stored a different document for the paper), SCHEMA / DUPLICATE_STAGE / DUPLICATE_RUN_ID (on pipeline/runs: a run lacks run_id, stage, source or created_at, names an unknown stage or field, or a stage or run_id is named twice, or no run is the record run), RUN_CONFLICT (on pipeline/runs/&lt;i&gt;: the run_id is stored with other fields), and STALE_ENTITY_HASHES (on base_study_id: the paper\&#39;s stored entities are hashed under an older entity hash version, so the upload is refused until they are rehashed), and VERDICT_KEY_NOT_IN_REVISION (on coordinate_parse/verdicts/&lt;i&gt;/key: an accept or relabel verdict names a key the revision lacks; distinct from MISSING and UNKNOWN_KEY).  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studysetsGet**
> StudysetList studysetsGet()

Get a list of studysets.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let search: string; //Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading `-` and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. (optional) (default to undefined)
let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)
let authors: string; //search authors (optional) (default to undefined)
let userId: string; //user id you want to filter by (optional) (default to undefined)

const { status, data } = await apiInstance.studysetsGet(
    search,
    sort,
    page,
    desc,
    pageSize,
    paginate,
    nested,
    name,
    description,
    authors,
    userId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **search** | [**string**] | Words to find in the name and description. Each word is matched whole after English stemming, not as a substring or a prefix. Words must all match unless joined by OR; quoted phrases, AND, NOT, a leading &#x60;-&#x60; and parentheses are understood too. A search of digits only is matched against the PMID instead, on records that have one. | (optional) defaults to undefined|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|
| **authors** | [**string**] | search authors | (optional) defaults to undefined|
| **userId** | [**string**] | user id you want to filter by | (optional) defaults to undefined|


### Return type

**StudysetList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studysetsIdDelete**
> studysetsIdDelete()

delete a studyset

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.studysetsIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studysetsIdGet**
> StudysetReturn studysetsIdGet()

Retrieve the information of a studyset with the matching studyset ID.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)
let summary: boolean; //return a lightweight summary payload with study metadata and per-analysis coordinate counts; incompatible with nested (optional) (default to undefined)
let gzip: boolean; //return the content as gzipped content (optional) (default to undefined)

const { status, data } = await apiInstance.studysetsIdGet(
    id,
    nested,
    summary,
    gzip
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|
| **summary** | [**boolean**] | return a lightweight summary payload with study metadata and per-analysis coordinate counts; incompatible with nested | (optional) defaults to undefined|
| **gzip** | [**boolean**] | return the content as gzipped content | (optional) defaults to undefined|


### Return type

**StudysetReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/gzip


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | studyset found |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studysetsIdPut**
> StudysetReturn studysetsIdPut()

Update a studyset.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    StudysetRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let studysetRequest: StudysetRequest; // (optional)

const { status, data } = await apiInstance.studysetsIdPut(
    id,
    studysetRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studysetRequest** | **StudysetRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**StudysetReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studysetsPost**
> StudysetReturn studysetsPost()

Create a studyset. When `source_id` is provided, Neurostore clones an existing studyset owned by any user into a new studyset owned by the caller, copying studies and (by default) annotations.

### Example

```typescript
import {
    StoreApi,
    Configuration,
    StudysetRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sourceId: string; //id of the resource you are either filtering/copying on (optional) (default to undefined)
let source: 'neurostore' | 'neurovault' | 'pubmed' | 'neurosynth' | 'neuroquery' | 'pubget'; //the source of the resource you would like to filter/copy from (optional) (default to 'neurostore')
let copyAnnotations: boolean; //When cloning a studyset, copy annotations and their notes when true (default). (optional) (default to true)
let studysetRequest: StudysetRequest; // (optional)

const { status, data } = await apiInstance.studysetsPost(
    sourceId,
    source,
    copyAnnotations,
    studysetRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **studysetRequest** | **StudysetRequest**|  | |
| **sourceId** | [**string**] | id of the resource you are either filtering/copying on | (optional) defaults to undefined|
| **source** | [**&#39;neurostore&#39; | &#39;neurovault&#39; | &#39;pubmed&#39; | &#39;neurosynth&#39; | &#39;neuroquery&#39; | &#39;pubget&#39;**]**Array<&#39;neurostore&#39; &#124; &#39;neurovault&#39; &#124; &#39;pubmed&#39; &#124; &#39;neurosynth&#39; &#124; &#39;neuroquery&#39; &#124; &#39;pubget&#39;>** | the source of the resource you would like to filter/copy from | (optional) defaults to 'neurostore'|
| **copyAnnotations** | [**boolean**] | When cloning a studyset, copy annotations and their notes when true (default). | (optional) defaults to true|


### Return type

**StudysetReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tablesGet**
> TableList tablesGet()

List all tables across studies.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let sort: string; //Parameter to sort results on (optional) (default to 'created_at')
let page: number; //page of results (optional) (default to undefined)
let desc: boolean; //sort results by descending order (as opposed to ascending order) (optional) (default to undefined)
let pageSize: number; //number of results to show on a page (optional) (default to undefined)
let paginate: boolean; //whether to paginate results (true) or return all results at once (false) (optional) (default to true)
let name: string; //search the name field for a term (optional) (default to undefined)
let description: string; //search description field for a term (optional) (default to undefined)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)

const { status, data } = await apiInstance.tablesGet(
    sort,
    page,
    desc,
    pageSize,
    paginate,
    name,
    description,
    nested
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Parameter to sort results on | (optional) defaults to 'created_at'|
| **page** | [**number**] | page of results | (optional) defaults to undefined|
| **desc** | [**boolean**] | sort results by descending order (as opposed to ascending order) | (optional) defaults to undefined|
| **pageSize** | [**number**] | number of results to show on a page | (optional) defaults to undefined|
| **paginate** | [**boolean**] | whether to paginate results (true) or return all results at once (false) | (optional) defaults to true|
| **name** | [**string**] | search the name field for a term | (optional) defaults to undefined|
| **description** | [**string**] | search description field for a term | (optional) defaults to undefined|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|


### Return type

**TableList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tablesIdDelete**
> tablesIdDelete()

delete a table

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.tablesIdDelete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tablesIdGet**
> TableReturn tablesIdGet()

Information about a specific table.

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let nested: boolean; //whether to show the URI to a resource (false) or to embed the object in the response (true) (optional) (default to undefined)

const { status, data } = await apiInstance.tablesIdGet(
    id,
    nested
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **nested** | [**boolean**] | whether to show the URI to a resource (false) or to embed the object in the response (true) | (optional) defaults to undefined|


### Return type

**TableReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tablesIdPut**
> TableReturn tablesIdPut()

update a table

### Example

```typescript
import {
    StoreApi,
    Configuration,
    TableRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let tableRequest: TableRequest; // (optional)

const { status, data } = await apiInstance.tablesIdPut(
    id,
    tableRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tableRequest** | **TableRequest**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**TableReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**422** | Unprocessable Entity |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tablesPost**
> TableReturn tablesPost()

create a table

### Example

```typescript
import {
    StoreApi,
    Configuration,
    TableRequest
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let tableRequest: TableRequest; // (optional)

const { status, data } = await apiInstance.tablesPost(
    tableRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tableRequest** | **TableRequest**|  | |


### Return type

**TableReturn**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **usersGet**
> UserList usersGet()

get list of users

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

const { status, data } = await apiInstance.usersGet();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**UserList**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **usersIdGet**
> User usersIdGet()

get an individual user

### Example

```typescript
import {
    StoreApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.usersIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**User**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **usersIdPut**
> User usersIdPut()

update an individual user

### Example

```typescript
import {
    StoreApi,
    Configuration,
    User
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let id: string; // (default to undefined)
let user: User; // (optional)

const { status, data } = await apiInstance.usersIdPut(
    id,
    user
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **user** | **User**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**User**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **usersPost**
> User usersPost()

create a user

### Example

```typescript
import {
    StoreApi,
    Configuration,
    User
} from './api';

const configuration = new Configuration();
const apiInstance = new StoreApi(configuration);

let user: User; // (optional)

const { status, data } = await apiInstance.usersPost(
    user
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **user** | **User**|  | |


### Return type

**User**

### Authorization

[JSON-Web-Token](../README.md#JSON-Web-Token)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

