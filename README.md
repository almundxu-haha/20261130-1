# 20261130-1
test


./vcf-download-tool depot binaries upload \
  --ops-fqdn <VCF Ops FQDN> --ops-auth-source LOCAL \
  --ops-user admin --ops-user-password-file ops-pass.txt \
  --depot-fqdn <Fleet Depot FQDN> \
  --sku VCF --vcf-version 9.1.1 \
  --component VRA --depot-store /data/vcf911


vc_address=<IP address>
cluster_id=domain-c<number>
session_id=$(curl -ksX POST --user '<SSO user name>:<password>' https://$vc_address/api/session | xargs -t)
curl -k -X GET -H "vmware-api-session-id: $session_id" -H "Content-Type: application/json" https://$vc_address/api/vcenter/namespace-management/clusters/$cluster_id | jq > proxy_data
curl -k -X PATCH -H "vmware-api-session-id: $session_id" -H "Content-Type: application/json" -d@proxy_data https://$vc_address/api/vcenter/namespace-management/clusters/$cluster_id

proxy_data content:
