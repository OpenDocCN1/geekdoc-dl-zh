When things go wrong, inference engineers need information to fix issues. Logs, both server logs and audit logs showing changes to an inference service, deliver that information in real time.

Observability cannot be siloed. When you build observability for inference, build it with deep integration into existing observability and alerting tooling – Grafana, Datadog, PagerDuty, Sentry – to put inference information in context with the rest of the application.

# 7.5 Client Code

Inference engineering draws on many technologies, from CUDA to Kubernetes. But there's one critical area that's often overlooked when optimizing for latency and building for scale: client code.

There are two sides of a call to an inference service:

+   - Client: The browser, agent, or application making a request to the inference engine.
+   - Server: The inference service that handles the client request and returns the model results.

The industry standard for client code is the OpenAI SDK, which supports a wide range of compatible providers in addition to OpenAI's own models. Popular AI engineering frameworks and libraries like LangChain, Vercel AI SDK, LiteLLM, LlamaIndex, and dozens more can also serve as clients.

Whether you're using an existing library or your own code, there is the potential for latency overhead or throughput bottlenecks. And for real-time applications, you may need a protocol other than HTTP, like WebSockets, to deliver a continuous connection.

![](bbox=[0.19, 0.77, 0.845, 0.865])

Figure 7.16: On-server inference time is just a fraction of the end-to-end latency for a given request.