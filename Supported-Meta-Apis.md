# Supported Meta Apis

Currently this library support all of [Instance Metadata and User Data - Instance Metadata](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html#instancedata-data-categories).

If you want to fetch metadata, at first instantiate Ec2Meta client like below.

```
client = Ec2Meta.client
```

And call these method.

data | code
---- | -----
ami-id | `client.ami_id`
ami-launch-index | `client.ami_launch_index`
ami-manifest-path | `client.ami_manigest_path`
ancestor-ami-ids | `client.ancestor_ami_ids`
block-device-mapping/ami | `client.block_device_mapping.ami`
block-device-mapping/ebs**N** | `client.block_device_mapping.ebs(no)`
block-device-mapping/ephemeral**N** | `client.block_device_mapping.ephemeral(no)`
block-device-mapping/root | `client.block_device_mapping.root`
block-device-mapping/swap | `client.block_device_mapping.swap`
hostname | `client.hostname`
iam/info | `client.iam.info`
iam/security-credentials/*role-name* | `client.iam.security_credentials(role_name)`
instance-action | `client.instance_action`
instance-id | `client.instance_id`
instance-type | `client.instance_type`
kernel-id | `client.kernel_id`
local-hostname | `client.local_hostname`
local-ipv4 | `client.local_ipv4`
mac | `client.mac`
network/interfaces/macs/**mac_addr**/device-number | `client.network.interfaces.macs(mac_addr).device_number`
network/interfaces/macs/**mac_addr**/ipv4-associations/**public_ip** | `client.network.interfaces.macs(mac_addr).ipv4_associations(public_ip)`
network/interfaces/macs/**mac_addr**/local-hostname | `client.network.interfaces.macs(mac_addr).local_hostname`
network/interfaces/macs/**mac_addr**/local-ipv4s | `client.network.interfaces.macs(mac_addr).local_ipv4s`
network/interfaces/macs/**mac_addr**/mac | `client.network.interfaces.macs(mac_addr).mac`
network/interfaces/macs/**mac_addr**/owner-id | `client.network.interfaces.macs(mac_addr).owner_id`
network/interfaces/macs/**mac_addr**/public-hostname | `client.network.interfaces.macs(mac_addr).public_hostname`
network/interfaces/macs/**mac_addr**/public-ipv4s | `client.network.interfaces.macs(mac_addr).public_ipv4s`
network/interfaces/macs/**mac_addr**/security-groups | `client.network.interfaces.macs(mac_addr).security_groups`
network/interfaces/macs/**mac_addr**/security-group-ids | `client.network.interfaces.macs(mac_addr).security_group_ids`
network/interfaces/macs/**mac_addr**/subnet-id | `client.network.interfaces.macs(mac_addr).subnet_id`
network/interfaces/macs/**mac_addr**/subnet-ipv4-cidr-block | `client.network.interfaces.macs(mac_addr).subnet_ipv4_cidr_block`
network/interfaces/macs/**mac_addr**/vpc-id | `client.network.interfaces.macs(mac_addr).vpc_id`
network/interfaces/macs/**mac_addr**/vpc-ipv4-cidr-block | `client.network.interfaces.macs(mac_addr).vpc_ipv4_cidr_block`
placement/availability-zone | `client.placement.availability_zone`
product-codes | `client.product_codes`
public-hostname | `client.public_hostname`
public-ipv4 | `client.public_ipv4`
public-keys/0/openssh-key | `client.public_keys(0).openssh_key`
ramdisk-id | `client.ramdisk_id`
reservation-id | `client.reservation_id`
security-groups | `client.security_groups`
services/domain | `client.services.domain`
spot/termination-time | `client.spot.termination_time`