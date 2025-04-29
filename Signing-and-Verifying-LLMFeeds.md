# Signing and Verifying LLMFeeds

## Why Signing?
Signing your `.llmfeed.json` files ensures their authenticity and integrity.

## How to Sign
1. Generate your key pair (private/public key).
2. Use standard tools (like OpenSSL) or the provided scripts (`generate_basic_spec.py` as a base).
3. Insert the public key hint in your feed metadata.

## How to Verify
1. Retrieve the signer's public key.
2. Use a verifier tool or the GitHub repository public keys.
3. Validate that the signed blocks match.

## Security Best Practices
- Keep your private key safe.
- Rotate keys if necessary.
- Only trust feeds with a verified public source.
