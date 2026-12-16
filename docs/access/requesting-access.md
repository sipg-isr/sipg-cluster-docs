# Requesting Cluster Access

1. Ask your SIPg supervisor or designated group contact to confirm whether you
   are eligible to request access.
2. Ask them for the approved private account-request channel and the information
   required for the request. Do not use public GitHub issues or discussions to
   request access.
3. Submit your request only through the private channel provided to you.
4. Wait for explicit approval and account-specific instructions before
   using cluster services.

When asking about access, be ready to briefly describe your research group and
the kind of work you expect to run.
If your supervisor or group contact cannot identify the current request
channel, ask them to confirm the approved process with the cluster
administrators. Never send passwords, private keys, or tokens with an access
request.

### SSH key requirement

Include an SSH public key with your access request. The matching private key must be protected by a strong, non-empty passphrase. For example, with OpenSSH, run `ssh-keygen -t ed25519` and enter a passphrase when prompted; do not leave it blank.

Send only the complete public key line from your `.pub` file through the approved private account-request channel. Never send your private key or its passphrase. We will never ask you for either.

Passphrase protection confirmed (do not enter the passphrase):

Yes

You should include the following information in the email message:

```

...

<email_body>

...

Supervisor Name:
Supervisor Email Address:

Your Name:
Your Username:
Your GitHub:
Your Email Address:
Your Mobile Phone:
Your ISR Room:
Your ISR Phone Number:

SSH Public Key (required; paste the complete line from your `.pub` file):

<paste public key here>

...

```

## Machine-readable field catalog

The [access-request schema](access-request.schema.json) describes the request fields and the requiredness explicitly stated in this guide. It is a field catalog, not an account registry, and does not validate SSH public-key contents. Submit real requests only through the approved private channel. Do not commit access-request records, personal details, or real SSH public keys to this public repository.
