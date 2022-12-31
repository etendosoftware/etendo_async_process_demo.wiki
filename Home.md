# Demo

## Overview

Async processes are a way of running tasks concurrently in the background, rather than sequentially in the foreground. This can be useful in Etendo for a number of reasons, including improving the performance and responsiveness of the platform, allowing users to perform multiple tasks at the same time, and allowing the platform to handle tasks that may take a long time to complete without disrupting the user experience.
Overall, the use of async processes in Etendo can help improve the efficiency and effectiveness of the platform, and make it easier for developers to build powerful and scalable applications.

## Steps

1. [Requirements](requirements.md)
1. [Start needed architecture](architecture.md)
   1. [Postgres](architecture.md#postgres)
   2. [Kafka](architecture.md#kafka)
2. [Install Etendo](install-etendo.md)
3. [Create needed services](services.md)
    1. [Data receive service](services/datareceive.md)
    2. [Job: Create Sales order](services/job-create-sales-order.md)
       1. [Create Sales Order](services/job-create-sales-order.md)
       2. [Alert with Result](services/job-alert-with-result.md)
