# Domain tools for the AI SDK

Let an agent built with the [AI SDK](https://ai-sdk.dev/docs/introduction) answer "when does this domain expire?" from the registry instead of from memory, look up DNS, find a free name with its price, and, when you allow it, change DNS records or buy the name.

```bash
npm install github:arabyhost/ai-sdk-domains ai zod
```

```ts
import { generateText, isStepCount } from 'ai';
import { domainTools } from '@arabyhost/ai-sdk';

const { text } = await generateText({
  model: 'openai/gpt-5-mini',
  prompt: 'When does iana.org expire, and who is its registrar?',
  tools: domainTools(),
  stopWhen: isStepCount(4),
});
```

These two tools need no key and no account:

| Tool | What it does |
| --- | --- |
| `domainExpiry` | Reads the expiry date, days left, registrar and status of any domain from its own registry, over RDAP |
| `dnsLookup` | Reads A, AAAA, CNAME, MX, NS, TXT, CAA or SOA records over DNS over HTTPS (Cloudflare) |

Some country registries, `.eg` and `.sa` among them, publish no dates. The tool then says so instead of guessing.

## With an ArabyHost key

[ArabyHost](https://arabyhost.com/en/) sells domains through an [API for resellers](https://arabyhost.com/en/domain-reseller/). A key adds three tools that only read:

```ts
import { arabyHostTools } from '@arabyhost/ai-sdk';

const tools = arabyHostTools({ key: process.env.ARABYHOST_DOMAIN_KEY });
```

| Tool | What it does |
| --- | --- |
| `checkDomains` | Whether up to 20 names are free, and what each costs to register and renew |
| `myDomains` | The domains in your account, with status and expiry date |
| `dnsRecords` | The DNS records of one of them |

**Try it now with the key `ahdp_test`.** It answers from sample data, with a balance that is not money, so you can build and test the whole agent before you open an account.

## Letting it change things

Nothing changes until you name the right in `allow`:

```ts
const tools = arabyHostTools({
  key: process.env.ARABYHOST_DOMAIN_KEY,
  allow: ['dns', 'register', 'renew'],
  maxPrice: 20,
  owner: {
    name: 'Omar Said', email: 'omar@example.org', phone_cc: '+20', phone: '1001234567',
    address: '12 Tahrir St', city: 'Cairo', zip: '11511', country: 'EG',
  },
});
```

| Right | Adds | Limits |
| --- | --- | --- |
| `dns` | `addDnsRecord`, `removeDnsRecord` | One record at a time; the others stay as they are |
| `register` | `registerDomain` | Costs at most `maxPrice`. The owner comes from your code, not from the model |
| `renew` | `renewDomain` | Costs at most `maxPrice` |

`maxPrice` is in your account's currency and covers a whole order: three years at 10.00 is 30.00. The tool reads the price first and refuses above the limit.

**A name is paid for once a day at most.** The order number is made from the name, the action, the years and the date. A model that calls the tool twice, or a run that starts again after a lost answer, gets the first order back.

## Asking a person first

To see each purchase before it happens, use the AI SDK's own [approval](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling#tool-execution-approval) (AI SDK 7):

```ts
toolApproval: {
  registerDomain: 'user-approval',
  renewDomain: 'user-approval',
},
```

## Good to know

- The tools work wherever the AI SDK takes tools: `generateText`, `streamText` and agents, with any model that can call tools.
- A refusal comes back to the model as `{"error": …, "code": …}` and the run goes on.
- Domain names are in Latin letters.
- AI SDK 5, 6 or 7 (`isStepCount` is called `stepCountIs` before 7), on Node.js 20 or newer; AI SDK 7 itself needs Node.js 22. Use it on a server: the key must not reach a browser.
- Without a key, nothing is sent to ArabyHost.

Vercel, who make the AI SDK, have no part in this package.

## Help

Guide in Arabic and English: [Domain tools for AI agents](https://arabyhost.com/en/guides/domain-tools-for-ai-agents/#with-vercels-ai-sdk). Questions: [support@arabyhost.com](mailto:support@arabyhost.com) or an [issue](https://github.com/arabyhost/ai-sdk-domains/issues).

MIT licence.
