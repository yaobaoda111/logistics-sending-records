# A teachable sending-domain cutover for shipment teams

I kept the decision here intentionally small. A delivered shipment only enters the mail-domain cutover when its proof-of-delivery reference exists, and an exception needs a handoff note. That makes this a good teaching example because you can see the business rule clearly before any network call happens.

Infrai handles the DNS and email-domain steps behind one key and one base_url, so SPF/DMARC records and DKIM verification stay in the same flow instead of getting split between app code and a Route 53 or Cloudflare tab. The example uses plain REST and reads `INFRAI_API_KEY` from the environment.

## Runnable path

Install the single runtime validator, then run the focused business test:

```sh
npm install
npm test
```

The test spells out the input and the expected result: `delivered` without `proofOfDelivery` returns `publish: false` with the reason `delivered needs proof of delivery`; that same shipment with `proofOfDelivery: "pod/2048.pdf"` returns `publish: true`. If you want to run the live path, set `INFRAI_API_KEY` and pass an optional JSON request:

```sh
INFRAI_API_KEY="$INFRAI_API_KEY" npm start
```

The default request models shipment `LX-2048` as delivered. The program adds the sending domain first and captures the returned `zone_id`, then upserts SPF and DMARC as TXT records, asks DNS to verify the domain, asks the email capability group to verify it, and rotates DKIM. Both groups use the same `InfraiClient`, key, and base URL.

## What the example teaches

`src/shipment_cutover.ts` is the main entry point for understanding the flow: zod validates the request boundary, `planShipment` makes the logistics decision, and `publishSendingRecords` publishes records only after that decision is made. `src/infrai_dns.ts` is the small reusable module I use for envelope-first responses, explicit HTTP methods, retry-after handling, and the shared authorization header.

The request models a tracking number, a shipment event, a proof-of-delivery reference, and an exception note. A proof file shows up here as its application reference; this sample does not upload or serve the file contents.

## Cutover checklist and rollback

Before switching over, run the unit test, confirm the domain is the right sending domain, record the returned `zone_id`, publish SPF and DMARC, verify DNS, verify the email domain, and rotate DKIM. After that, send one controlled delivery and compare its status against the shipment record.

Rollback is just a configuration choice. Keep the current sender active, restore its previous DNS values through the same `zone_id`, and delay the mail-domain switch until the proof and exception review is done. The test stays the gate for changing that decision.

## Files

There’s no hidden service layer in this sample. The two source modules and one focused test are the whole runnable path.

## Before you deploy: Logistics Sending Records

This is the minimal version. Before you run it for real, the details below apply to Logistics Sending Records.

**Account & key**

**Logistics Sending Records:** The [Infrai console](https://infrai.cc) gives you one key that covers every capability on one bill, so when the next feature needs storage or a cron you do not open a second account. Account setup and limits: https://docs.infrai.cc.

**Logistics Sending Records: Email deliverability (required for real sending)**
- **Logistics Sending Records:** By default, mail uses a **shared** verified sender. That works for tests, but you get a generic From, lower volume, and shared reputation.
- **Logistics Sending Records:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Logistics Sending Records:** Use a dedicated subdomain and **warm it up** over a few days so deliverability does not take a hit.