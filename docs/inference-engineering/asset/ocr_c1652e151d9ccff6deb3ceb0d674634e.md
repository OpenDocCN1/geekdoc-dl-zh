requirements, where user data from their country cannot be processed on servers in a different country.

For example, having one cluster in a provider near Toronto and another in a provider near New York lets you keep Canadian data in Canada and American data in the United States while providing minimal latency overhead to users across the geographic region.

# ## 7.4 Testing and Deployment

In addition to any replica-level testing and benchmarking performed while configuring the inference engine, it’s important to test systems end-to-end before deployment.

There are several strategies for testing inference:

+   * Manual testing: Writing scripts (or clicking buttons) to send synthetic traffic to an inference service.
+   * Load testing: Automatically sending a large volume of traffic to test a system’s ability to scale and maintain performance.
+   * Shadow traffic: Copying live traffic to test deployments to measure performance under real-world conditions.

Testing inference services is expensive. It takes engineering time to configure the tests and measure the results, and it takes GPUs to run inference for the test traffic. To a degree, that’s just the cost of doing business, but think carefully about how to minimize testing expenses. For example, shadow traffic testing could start with copying a random sample of production traffic, followed by a shorter-duration load test.

When testing, keep in mind that AI product usage generally fluctuates on daily and weekly cycles.

Once you’re confident in the performance and stability of your updated inference system, it’s time to deploy to production.