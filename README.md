# List of errors
This is a list of all the errors encountered when trying to `terraform apply`
![image of errors](./all%20errors.png)

# What we did to fix each error
## Missing required argument
route_table_id was fixed after error 2 was resolved
## Unsupported argument 1
route_tble_id was changed to route_table_id

## Unsupported argument 2
subnt_id was changed to subnet_id

## Unsupported argument 3
from_prt was changed to from_port
## Invalid function argument
the cloud-init.yaml file exists in /scripts/cloud-init.yaml not /module/scripts/cloud-init.yaml, removed /module to fix this

## Error we fixed before running `terraform apply`
sbnet_web_id was changed to subnet_web_id

# Success!
After fixing all the errors we could access the nginx server through the internet

![image of nginx default page](./success.png)