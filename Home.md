> This repo is a work in progress. Contact with info@etendo.software to get the final version.


## Overview

Async processes are a way of running tasks concurrently in the background, rather than sequentially in the foreground. This can be useful in Etendo for a number of reasons, including improving the performance and responsiveness of the platform, allowing users to perform multiple tasks at the same time, and allowing the platform to handle tasks that may take a long time to complete without disrupting the user experience.
Overall, the use of async processes in Etendo can help improve the efficiency and effectiveness of the platform, and make it easier for developers to build powerful and scalable applications.

## TOC

1. [Requirements](01.-Requirements)
1. [Start needed architecture](02.-Architecture)
   1. [Postgres](Architecture#postgres)
   2. [Kafka](Architecture#kafka)
2. [Install Etendo](03.-Install-Etendo)
3. [Create needed services](04.-Services)
    1. [Data receive service](04.i.-Data-receive)
    2. [Job: Create Sales order](04.ii.-Job-create-sales-order)
       1. [Create Sales Order Action](04.ii.-Job-create-sales-order#create-sales-order-action)
       2. [Alert with Result](04.ii.-Job-create-sales-order#alert-with-result)

