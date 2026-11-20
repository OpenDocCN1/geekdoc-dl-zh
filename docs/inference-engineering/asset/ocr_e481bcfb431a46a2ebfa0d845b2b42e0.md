When individual clusters, regions, or cloud providers go down, seamlessly failing over to another workload plane keeps reliability high and latency low.

# 7.3.4 Security and Compliance

Cloud infrastructure has been a hot topic for security and compliance departments for more than twenty years. For AI models to power mission-critical applications, inference must be both secure and compliant.

Security and compliance conversations generally center around three areas:

+   - **User data**: Security and compliance departments want to ensure all data, including user inputs and model outputs, is protected.
+   - **Model weights**: For companies with fine-tuned or proprietary models, the weights are an invaluable trade secret.
+   - **Infrastructure**: GPUs themselves and access to intelligence are both targets for abuse.

One of the easiest decisions you can make to improve security is to simply not store user inputs or model outputs. This may not be possible – you might have logging requirements or user agreements to retain usage data for future model training – but if you don't need to retain user data, you can reduce your attack surface.

Securing AI inference workloads and associated data is similar to securing any other containerized workload. Data encryption, container security, network and access controls, and workload isolation, all validated by extensive third-party penetration testing, remain the gold standard.

Increasingly, inference engineers need to support applications running in regulated industries and compliance-heavy regions. One place where multi-cloud infrastructure helps is that in order for your application to comply with a certification like SOC 2 Type II or a regulation like HIPAA, your providers generally must also be compliant. In this case, being able to move workloads to compliant providers is useful.

Another benefit of multi-cluster infrastructure is running one model across multiple regions. Certain industries and countries have data residency