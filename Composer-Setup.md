Follow the steps below to create a Composer environment for this class. 

1. Enable the Cloud Composer API
1. From the Create Environment drop-down, choose Composer 2 Environment
1. Name your Composer environment (e.g. airline-orchestration)
1. Image version: composer-2.6.0-airflow-2.6.3
1. Service account: Compute Engine default service account
1. Check the box to grant the Cloud Composer v2 API Service Agent Extension role and click the Grant button
1. Resilience mode: Standard resilience (default)
1. Environment resources: Custom
1. Change the memory setting on the Worker from 2G to 3.25G
1. Accept all other defaults
1. Click the Create button