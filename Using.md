# Service instance

## Create
The usual flow consists of the following commands:

   ```bash
   # List all the services available to your organization and space.
   cf marketplace

   # Create empty template plans. 
   # `<myservice>` is the unique (per space) name of your service 
   cf create-service metering standard <myservice>

   # Bind the service instance to your application
   cf bind-service <myapp> <myservice>

   # Update your app environment
   cf restart <myapp>
   ```

## Delete
Execute these commands:
   ```bash
   # Remove the credentials created for your application
   # from the _VCAP_SERVICES_ environment variable
   cf unbind-service <myapp> <myservice>

   # Unbind the service instance from all apps and deletes it
   cf delete-service metering standard <myservice>
   ```

# Dashboard
The Abacus Service dashboard offers the following features:
* Displays metering plan associated with a resource provider and allows you to update plan.
* Define and maintain new [Measures](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Measures) and [Metrics](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Metrics)
* Maintain the required functions - [meter](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#meter), [accumulate](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#accumulate), [aggregate](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#aggregate) and [summarize](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#summarize) - for the Metric


## Access

🚨 To use the service dashboard first bind an application to your Abacus service instance. 🚨 

1. To get the dashboard URL from CLI using following command:
   ```bash
   cf service <service-instance-name>
   ```
1. Log on using dashboard url. 

## Usage
The dashboard shows the metering plan for the resource provider application that is bound to the service instance. The metering plan has a sample Measure and a sample Metric.

1. Navigate to the metering plan to maintain the Measures and Metrics of the metering plan.
1. On the Measures tab, the application developer can add/edit/delete the Measures for the metering plan.
1. On the Metrics tab, the application developer can add/edit/delete the Metrics for the metering plan.
1. Navigate to a metric to maintain the details of the metric and its relevant functions - meter, accumulate, aggregate and summarize