# 20261130-1
test
AiCW0MO2UskeER0bomAQw43koShR3Wy
W


./vcf-download-tool binaries list --sku VCF --vcf-version 9.1.1.0 \
  --depot-download-token-file token.txt --type INSTALL --latest false

./vcf-download-tool binaries download --sku VCF --vcf-version 9.1.1.0 \
  --depot-download-token-file token.txt \
  --component VRA --type INSTALL --depot-store /data/vcf911

  echo '<VCF Ops admin 密碼>' > ops-pass.txt

./vcf-download-tool depot binaries upload \
  --ops-fqdn <VCF Ops FQDN> --ops-auth-source LOCAL \
  --ops-user admin --ops-user-password-file ops-pass.txt \
  --depot-fqdn <Fleet Depot FQDN> \
  --sku VCF --vcf-version 9.1.1.0 --type INSTALL \
  --component VRA --depot-store /data/vcf911

  ./vcf-download-tool depot binaries list \
  --ops-fqdn <VCF Ops FQDN> --ops-auth-source LOCAL \
  --ops-user admin --ops-user-password-file ops-pass.txt \
  --depot-fqdn <Fleet Depot FQDN> --vcf-version 9.1.1.0
