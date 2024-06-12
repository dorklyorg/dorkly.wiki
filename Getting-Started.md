# One time setup
## First steps
1. Determine your [project](https://docs.launchdarkly.com/home/getting-started/vocabulary#project) scope and come up with a short name.
2. Determine your starting [environments](https://docs.launchdarkly.com/home/getting-started/vocabulary#environment). These can be changed later so it's ok to use the defaults.
3. Provision your infrastructure using the [dorkly-flags Terraform module](https://registry.terraform.io/modules/dorklyorg/dorkly-flags/aws/latest). [Example](https://github.com/dorklyorg/terraform-aws-dorkly-flags/blob/main/examples/main/main.tf)

## Setting up your application with a properly configured LaunchDarkly SDK
Instructions and examples are auto-generated for each environment in the GitHub repo. Once your infrastructure is provisioned, you can find the instructions in the `project/environments/<env>/README.md` file.
You can also look at dev environment in the [example flags repo](https://github.com/dorklyorg/dorkly-flags-example/tree/main/project/environments/dev)

Best practices suggest wiring in all properties via terraform (the module outputs the necessary values). However, you can also manually configure the SDK.
