# FACT (FaaS Cost Minimization Tool)
## Cost Minimization in Function-as-a-Service Computing
Deployment of serverless functions are subject to costs that are calculated based on a number of factors. One of these factors is the amount of memory reserved on the deployed server. Reservation of excessive memory increases costs unnecessarily. On the other hand, increasing the **amount of available memory** decreases the function execution time, which is also a factor that contributes to cost. Moreover, insufficient memory can degrade the quality of service. We propose _an automated approach_ for optimizing the amount of memory to be reserved for servers where functions are deployed. 

![](https://drive.google.com/thumbnail?id=13o871r70oQBTE3DwlT126CU3I1F49Iu2&sz=w500-h300)

First, we measure the running time of a given function in various memory settings and derive a **regression model**. We define an objective function and a set of constraints based on this regression model and the configuration space. We obtain _a nonlinear programming model_, which is solved to determine the optimal memory setting for minimizing cost. We evaluate our approach with an industrial case study on the use of Amazon Web services in the context of Smart Home applications. We show that our approach is effective in accurately estimating the impact of memory settings on runtime performance and determining optimal settings leading to significant cost reductions.

`cost = t × c × (m/1024) × p`
* t: average function execution time in seconds
* c: invocation count
* m: allocated memory in MB
* p: price per invocation in $

> Our overall cost minimization approach involves 3 stages: 
1. Performance Analyzer
2. Configuration Optimizer
3. Function Profiler 

### 1) Performance Analyzer
Performance Analyzer takes the serverless function to be deployed as input. This function gets executed in various memory settings and its running time is measured for every setting. Measurements are currently repeated 10 times for every memory setting that is a multiple of STEP Variable. The average of measurements for each setting is recorded. Then regression analysis (curve fitting) is performed to find a model that describes the relation between the available memory for the function and its running time.

### 2) Configuration Optimizer
Optimization stage takes the result of regression analysis as input. This result is actually the running time (t) as a function of the available memory (f (m)). This function is used both for defining the objective function and for defining one of the constraints in the optimization process since t must be kept below a certain limit for not compromising the quality of service.
The second input of the Optimization stage is the configuration space for the deployment of a serverless function. This basically
specifies the possible memory settings that can be used. The model used for optimization is listed as following;

         z = min m × f (m)

                      s.t.

                  m ≤ MAX,

                  m ≥ MIN,

         m − w × STEP = 0,

                    w ≥ 0,

             f (m) ≤ LIMIT

The objective is to minimize m × f (m). f (m) gives the running time of the function, t in terms of m. These two factors, m and t are the only controlled contributing factors for cost. The first 4 constraints are defined based on the configuration space. The first and second constraints define the maximum (MAX ) and minimum (MIN ) memory settings available, respectively. The third and the fourth constraints specify the step size (STEP). These two equations basically enforce that m is a multiple of STEP, i.e., m ≡ 0mod (STEP). For instance, one can allocate memory for AWS Lambda functions as multiples of 64 MB. Hence, the STEP parameter should be set as
64 for AWS. The last constraint specifies the limit on t (LIMIT), which is specified as a function of m (i.e., f (m)) as derived
in the Estimation stage. The model is instantiated with concrete values for parameters MAX, MIN, STEP, LIMIT and solving this model instance provides the optimal value of m for the server configuration.

### 3) Function Profiler

Function Profiler takes the computed m and runs a number of tests to validate that t remains below the specified limit for this setting. We currently set the number of tests as 100. Performance measurements are reported as a result of this stage. In case the validation fails, the process should start over with the Estimation stage and redefinition of constraints 