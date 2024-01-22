# Connectors and the Connector Proxy

## Service Tasks

1. Allow communication with external systems
1. In the core SpiffWorflow library, implemented using the [delegate pattern](https://github.com/sartography/SpiffWorkflow/blob/main/SpiffWorkflow/spiff/specs/mixins/service_task.py#L51)
   1. SpiffWorkflow has no knowledge of "http/Get", "aws/StartEC2Instance", "os/SpawnProcess"
   1. SpiffWorkflow handles parsing extensions, evaluating expressions, delegation to the host app, updating task data
1. The host application is responsible for the communication to the external system

## Connector Proxy

1. Middle man for external communication from the backend of Spiff Arena
   1. Tailored for the backend, but could be used by other host applications
1. Made up of some [group of Connectors](https://github.com/sartography/connector-proxy-demo/blob/main/pyproject.toml#L14) and a [discovery mechanism](https://connector-proxy.spiffdemo.org/v1/commands)
1. Brokers communication to/from Connectors in a [generic fashion](https://github.com/sartography/spiffworkflow-proxy/blob/main/src/spiffworkflow_proxy/blueprint.py#L56)
1. Allows the backend to remain agnostic to all external dependencies needed for varying deployments, avoiding things like:
   1. ClientA wants to write to AWS, ClientB refuses to use any app with any mention of AWS
   1. ClientA requires an old version of SomeSDK, ClientB requires a bleeding-edge version that would conflict
   1. ClientA really needs to talk to a library that is written in Java
   1. ClientA has a proprietary library that cannot be included in the backend
1. When the backend needs to facilitate a ServiceTask delegate call from SpiffWorkflow it does so in a [generic fashion](https://github.com/sartography/spiff-arena/blob/main/spiffworkflow-backend/src/spiffworkflow_backend/services/service_task_service.py#L196) allowed by the Connector Proxy abstraction

## Connectors

1. Isolated Python packages that conform to a pre-defined protocol
1. Do the "actual work" of talking to an external system
   1. Use data provided by the Connector Proxy to form the needed request
   1. Make the request using the required protocol/sdk (xero-sdk/HTTPS/FTP/Gopher/Fax/OS System Calls/docker run)
   1. Use the result to form a response that can be returned through the Connector Proxy
1. Examples
   1. [xero](https://github.com/status-im/spiffworkflow-connector/blob/master/connectors/connector-xero/connector_xero/commands/createInvoice.py)
   1. [waku](https://github.com/status-im/spiffworkflow-connector/blob/master/connectors/connector-waku/connector_waku/commands/sendMessage.py)
   1. [aws](https://github.com/sartography/connector-aws/blob/main/src/connector_aws/commands/uploadFile.py)
   1. [smtp](https://github.com/sartography/connector-smtp/blob/main/src/connector_smtp/commands/send_email.py)
   1. [http](https://github.com/sartography/connector-http/blob/main/src/connector_http/commands/get_request.py)

## External Contributions More Than Welcome

1. Connector Proxies and Connectors make for excellent targets for external contributions
1. Can be written in any language and don't require full working knowledge of Spiff Arena or BPMN
1. Can utilize Spiff Arena's docker containers and [set a custom Connector Proxy URL](https://spiff-arena.readthedocs.io/en/latest/DevOps_installation_integration/configure_connector_proxy.html) on boot
