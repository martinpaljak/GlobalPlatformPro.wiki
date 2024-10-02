## Receipt verification
> [!NOTE]
> Currently only AES-CMAC receipts are supported.

To enable receipt verification, specify the receipt key with `--receipt-key`. If the receipt verification fails, `gp` will exit with a non-null exit code. To ignore receipt verification (while still providing the receipt key as an argument), use the `--force`.