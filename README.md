# Lead Capture to CRM with WhatsApp Follow-up

## What this template does

This workflow receives a lead from any webhook caller (website form, ad form, or API), then:

1. Validates the submission (name plus phone or email) and normalizes the phone number.
2. Creates a HubSpot contact with the lead details.
3. Sends a three-step WhatsApp follow-up sequence: an instant confirmation message, a 24-hour follow-up, and a 72-hour close-out.
4. Writes a completion record when the last message has been sent.

It uses a Webhook trigger, so it runs on any n8n instance that can receive webhooks (n8n Cloud, or self-hosted with a reachable URL).

## How to use

1. Import this workflow into n8n (workflow JSON: `n8n-workflow.json` in this repository).
2. Set up the two credentials:
   - **HubSpot (OAuth2)**: HubSpot app with the scopes `crm.objects.contacts.read` and `crm.objects.contacts.write`; connect it to the portal that owns your contacts.
   - **WhatsApp Business (API)**: WhatsApp Business Account ID, Phone Number ID, and a permanent access token from Meta Business Suite.
3. Open the `Create HubSpot Contact` and `Send WhatsApp Message` nodes and select your credentials.
4. Copy the workflow's Webhook URL and point your form or ad platform's postback at it.
5. Activate the workflow. The three-step sequence (0h / 24h / 72h) is driven by wait nodes; adjust the text in the Code nodes to match your language and offer.

## Notes

- The HubSpot node creates a contact per run; there is no dedupe step in the workflow, so the same lead submitted twice creates two HubSpot contacts.
- WhatsApp requires your Business account to be approved for the Business API; test with your own number first.

## Provenance

See `PROVENANCE.md` in this directory (exported from n8n 1.x, validated via GitHub Actions).

---

## More templates

Browse 752 niche website and automation kits (static HTML from `$10`, Next.js from `$15`, n8n automations from `$20`):

**https://teamcaligex-eng.github.io/caligex-templates/**

Card checkout: https://whop.com/momentum-lab-4b5a