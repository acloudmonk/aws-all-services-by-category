# Amazon Location Service

[Front-End Web & Mobile](README.md) · [AWS Amplify](aws-amplify.md) · [Amazon API Gateway](../serverless/amazon-api-gateway.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon Location Service offers maps, address and place search, routes, tracking, and geofencing. Learn which capability answers each question, how to handle an uncertain location, and how to review where location data and permissions flow. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/location/) · [Developer Guide](https://docs.aws.amazon.com/location/latest/developerguide/what-is.html) · [FAQ](https://aws.amazon.com/location/faqs/) | Compare the service's supported operations, data providers, licensing, and Regions. |
| [Pricing](https://aws.amazon.com/location/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/location.html) | Estimate map requests, searches, route calculations, tracker updates, and applicable quotas for the design. |
| [Maps API](https://docs.aws.amazon.com/location/latest/APIReference/API_geomaps_GetTile.html) · [Places API](https://docs.aws.amazon.com/location/latest/APIReference/API_Operations_Amazon_Location_Service_Places_V2.html) · [Amazon Location API reference](https://docs.aws.amazon.com/location/latest/APIReference/) | Check operation-specific parameters and response contracts for maps, geocoding and routing. |
| [MapLibre tools and libraries](https://docs.aws.amazon.com/location/latest/developerguide/dev-maplibre.html) · [API keys](https://docs.aws.amazon.com/location/latest/developerguide/using-apikeys.html) | Read integration choices for compatible map clients and the restrictions supported for client-side map access. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Maps](https://docs.aws.amazon.com/location/latest/developerguide/choose-maps-apis.html) | A map style and tiles render the base map. The application supplies its approved markers and interactions and reviews attribution, provider terms, coverage, and user accessibility. |
| [Geocode](https://docs.aws.amazon.com/location/latest/APIReference/API_geoplaces_Geocode.html) · [SearchText](https://docs.aws.amazon.com/location/latest/APIReference/API_geoplaces_SearchText.html) | Use geocoding to resolve an address and search for relevant places when the user supplies a less specific query. Review result ordering and ambiguity. Keep coordinates in the documented longitude, latitude order. |
| [CalculateRoutes](https://docs.aws.amazon.com/location/latest/developerguide/calculate-routes.html) | A route estimate depends on endpoints, mode, departure or arrival assumptions, and supported options. Straight-line distance and service-supplied route duration answer different questions. |
| [Tracking](https://docs.aws.amazon.com/location/latest/developerguide/trackers.html) · [Geofences](https://docs.aws.amazon.com/location/latest/developerguide/geofences.html) | Trackers accept device positions. Geofences evaluate boundaries and can support entry or exit events. Define sampling, stale readings, permission, consent, and event handling if the use case needs continuous tracking. |
| [Authentication options](https://docs.aws.amazon.com/location/latest/developerguide/using-apikeys.html) | Use only supported scoped operations in browser-key scenarios and check usage and access controls. Make backend API calls through an authorized identity with appropriate permissions for the required actions. |

### Let a shopper choose a pickup location

**Design exercise** using fictional inputs.

A shopper has opted to pick up a fictional order near a location they enter. The UI can show two pickup sites as map markers and compare routes after the shopper confirms a candidate. It has no continuous tracking requirement.

| Step | Expected behavior |
| --- | --- |
| Render known pickup options | Draw the two sample markers from approved location data. Preserve a text list for keyboard and assistive-technology users. |
| Resolve the search | The synthetic search returns Downtown and North Campus. Ask the shopper to confirm if addresses are ambiguous. Save only what the chosen workflow needs. |
| Compare supported routes | Use the selected pickup and travel mode to interpret mock distances and durations. A supplied car-route fixture shows 12 minutes to Downtown and 18 minutes to North Campus. Display the times as estimates with accessible labels. |
| Handle a failure or stale search | Keep the text list available while a map or route request fails. Ignore a response for an older search after the shopper selects a different candidate. |

Client-side map browsing supports fast exploration. A backend can coordinate route input rules and logging policy, and it adds a call path and ownership decisions. Keep the transport contract and test fixtures independent of actual customer coordinates. Both the address choice and the route estimate should remain understandable when the map fails. [Geocode result contract](https://docs.aws.amazon.com/location/latest/APIReference/API_geoplaces_Geocode.html) · [Routes request contract](https://docs.aws.amazon.com/location/latest/developerguide/calculate-routes.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Marker appears in the wrong place | Check coordinate order, expected bounds, selected place result, precision, and map layer input. Inspect the synthetic coordinates independently from the visual marker. | [Geocode API](https://docs.aws.amazon.com/location/latest/APIReference/API_geoplaces_Geocode.html) |
| Map works in staging and fails on another origin | Check the endpoint and access key restrictions, origin and request parameters. Compare public config between deployments and keep keys and addresses out of logs. | [API key usage](https://docs.aws.amazon.com/location/latest/developerguide/using-apikeys.html) |
| Route estimate does not match the shopper's expectations | Check chosen mode, endpoints, time assumptions, and coverage. Distinguish a different route definition from a stale response after a new selection. | [CalculateRoutes](https://docs.aws.amazon.com/location/latest/developerguide/calculate-routes.html) |

## Videos and training

Use these recordings as viewing material. Consult the current documentation for supported versions, configuration and availability.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Location Service](https://www.youtube.com/watch?v=8ZqMSVVaGPA) | Amazon Web Services | 2021-02 | Compare maps, places, routes and device-position features. |
| [Explore the Capabilities of Amazon Location Service](https://www.youtube.com/watch?v=wBYYm2XxZ7U) | Amazon Web Services | 2021-06 | Review Amazon Location capabilities and what each part contributes to an app. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Use Geocoding and Reverse Geocoding in Amazon Location Service \| Amazon Web Services](https://www.youtube.com/watch?v=Hmw5xjo183U) | Amazon Web Services | 2022-07 | Trace geocoding and reverse geocoding and evaluate result ambiguity. |
| [Add Amazon Location Service Maps to your Web Applications](https://www.youtube.com/watch?v=mtV3uJY917g) | Amazon Web Services | 2021-06 | Map display and frontend integration. Check the current Maps API and MapLibre guide. |
| [AWS AMER Summit Aug 2021: Build secure, location-based applications on AWS](https://www.youtube.com/watch?v=uHk5CYVyx-s) | AWS Events | 2021-11 | Location application access and security patterns. Check current authentication options. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Notify Customers of Incoming Deliveries Using Amazon Location Service](https://www.youtube.com/watch?v=VHSFb9bPqMM) | Amazon Web Services | 2021-06 | Review the delivery notification project and the role of tracking and geofencing. |
| [Building Apps in Southeast Asia with GrabMaps and Amazon Location Service \| Amazon Web Services](https://www.youtube.com/watch?v=I0_Rp-SvLWQ) | Amazon Web Services | 2023-01 | Study a regional provider and coverage decision in an app. |
| [Amazon Location Service enhancements & automated horizontal scaling w/ Amazon Aurora PostgreSQL](https://www.youtube.com/watch?v=9Hn0Bb0qoM8) | AWS Events | 2024-11 | AWS On Air update. Follow the segment covering Amazon Location service enhancements. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version map and routing configuration for the intended Region and environment. Use local contract fixtures for ambiguous addresses, reversed coordinates, network errors and delayed route results. Review browser request allowances separately from IAM roles for backend route, tracking, or geofence operations. | [Amazon Location IAM authorization](https://docs.aws.amazon.com/location/latest/developerguide/security-iam.html) · [MapLibre integration](https://docs.aws.amazon.com/location/latest/developerguide/dev-maplibre.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved location service design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-location-placeindex.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform location_place_index](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/location_place_index) |
| AWS CLI and SDK | Inspect the request and response for `describe-place-index`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-place-index](https://docs.aws.amazon.com/cli/latest/reference/location/describe-place-index.html) · [Boto3 location](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/location.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Amazon Location IAM authorization](https://docs.aws.amazon.com/location/latest/developerguide/security-iam.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit location precision, collection, and retention to the approved product need. Review applicable data provider terms and attribution and check response caching and log redaction. Define who owns user consent, map availability, provider coverage, request budgets, and any follow-up processing of geofence events. [Amazon Location security](https://docs.aws.amazon.com/location/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map the pickup page requirements to maps, search, geocoding and routes. |
| 2 | Work through the example | Choose a result from an ambiguous fixture and explain how the UI handles an unavailable route. |
| 3 | Check operational evidence | Review map access and design a test for reversed coordinates and stale search results. |

## Start-here bookmarks

- [Map APIs](https://docs.aws.amazon.com/location/latest/developerguide/choose-maps-apis.html) for map and client choices.
- [Places Geocode](https://docs.aws.amazon.com/location/latest/APIReference/API_geoplaces_Geocode.html) for address lookup.
- [Routes CalculateRoutes](https://docs.aws.amazon.com/location/latest/developerguide/calculate-routes.html) for route estimates.
