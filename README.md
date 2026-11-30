# 20261130-1
test


./vcf-download-tool depot binaries upload \
  --ops-fqdn <VCF Ops FQDN> --ops-auth-source LOCAL \
  --ops-user admin --ops-user-password-file ops-pass.txt \
  --depot-fqdn <Fleet Depot FQDN> \
  --sku VCF --vcf-version 9.1.1 \
  --component VRA --depot-store /data/vcf911
