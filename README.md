# RFC8366 examples

This is a repository of example voucher requests, vouchers, as well as IDevID
and LDevID.
This relates to RFC8366, https://www.rfc-editor.org/info/rfc8366/
(rf8366bis is a work in progress)

The private keys are present! This is intentional. They are not valuable.

Each directory contains:

* device.crt: the IDevID signed by a manufacturer.
* key.pem: the private key associated with the above.
* masa.crt: the EE certificate (public key) that signs vouchers
* vendor.crt: the CA key that signed the IDevID

Many directories are named for the IEEE OUI (MAC Address) assigned to the device.  (This 00D0E5 prefix was assigned to a defunct company)

This repo will typically be used as test data/reference for MASA and Registrar via git submodule, often to "spec/files/product"

# Where is it

The master copy is now at: https://codeberg.org/AnimaGUS-minerva/rfc8366-examples.git

Historically, this was at: https://github.com/AnimaGUS-minerva/rfc8366-examples.git
