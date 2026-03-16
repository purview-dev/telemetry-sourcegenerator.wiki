## Sample Application

The sample app shows a basic usage of an a [multi-target](./Multi-Targeting) telemetry interface for a weather-reporting service hosted in .NET Aspire Host.

There is also a basic series of unit tests in `SampleApp.APIService.UnitTests` demonstrating how to assert against telemetry calls with specific parameters.

### Running the Dashboard and Viewing Telemetry

To use application and view it's telemetry, simply open the solution and run the .NET Aspire `SampleApp.AppHost` project. Once loaded, you can click the link in the endpoint column of the running application to load a [Scalar](https://scalar.com/)-based UI where you can interact with the application.

| Step | Image |
| --- | --- |
| Open the project and find the Endpoint column, click the link to the running application. | ![.NET Aspire Dashboard showing the running application](./assets/AppHostEndpointView.png) |
| Scroll down to the endpoint you want to test, and click the `Test Request` button. | ![Showing the Scalar Endpoint view](./assets/ScalarEndpointView.png) |
| Press the ![Scalar Play Button](./assets/ScalarPlayButtonScreenShot.png) (`Play`) button a few times to sent the request. It's a good idea to send a lot of requests to see how the telemetry appears in the dashboard. This includes randomly simulated failures. | ![Showing the Scalar Play button to send a request to the service.](./assets/ScalarPlayButton.png) |

The resulting telemetry will appear in the various sections of the .NET Aspire dashboard. Here are some examples:

| Dashboard view | Image |
| --- | --- |
| Dashboard failures in the project list. | ![Failures visible in the .NET Aspire project list](./assets/AspireProjectListFailure.png) |
| Console logs view of the running service. | ![Console logs view](./assets/AspireConsoleLogsView.png) |
| Structured logs view of the running service. | ![Structured logs view](./assets/AspireStructuredLogsView.png) |
| Traces view. | ![Traces view](./assets/AspireTracesView.png) |
| Traces view, with `Activity` and associated `ActivityEvent`s and properties. | ![Activity and ActivityEvent details](./assets/AspireTracesWithEvents.png) |
| Metrics view, with the sample apps metrics highlighted. | ![Metrics view](./assets/ApsireMetricsView.png) |
| Metrics histogram view. | ![Metrics histogram view](./assets/AspireMetricsHistogramView.png) |
