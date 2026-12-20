<h1 align="center">Ahammed Anas Nihal</h1>
<p align="center"><strong>Full-stack developer</strong> &nbsp;·&nbsp; Kerala, India</p>

<p align="center">
  <a href="https://anasnihal-portfoliio.vercel.app"><strong>Portfolio ↗</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/ahammed-anas-nihal-8772b1220/">LinkedIn ↗</a> &nbsp; / &nbsp;
  <a href="mailto:anasnihal03@gmail.com">Email ↗</a>
</p>

I build web applications with React, TypeScript and Django. I also build Python tools for running AI workflows locally. My favorite problems involve what happens between a user action and a result, from a payment confirmation to a model calling a tool.

## Professional work

<table>
<tr>
<td width="68%" valign="top">
<h3><a href="https://www.nexentcorp.com/">Nexentcorp ↗</a></h3>
<p>I worked on the website and backend for Nexentcorp, helping people explore business setup, visa and government services in the UAE.</p>
</td>
<td width="32%" valign="top">
<h4>Live website</h4>
<p><a href="https://www.nexentcorp.com/">nexentcorp.com ↗</a></p>
<p><code>Nexent-Backend</code> · Private</p>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://www.healthweb.in/">Healthweb ↗</a></h3>
<p>Hospital teams can update their website from a phone, publishing announcements, tenders and reports from one dashboard.</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://www.solar1erp.com/">Solar1 ERP ↗</a></h3>
<p>Solar installers can track each job from the first quote through installation, invoicing and follow-up service.</p>
</td>
</tr>
</table>

## Currently building

### Replay &nbsp; · &nbsp; Backend time-travel debugger &nbsp; `In progress`

**Can I reproduce a failed checkout without charging the customer twice?**

I'm building a Python debugger that records how a backend request runs. In the local prototype, I can inspect a simulated payment, reproduce the failure and test a fix against the same recorded response.

| 01 &nbsp; Record | 02 &nbsp; Replay | 03 &nbsp; Verify |
| :--- | :--- | :--- |
| Save the payment response and inspect the failed order. | Reproduce the missing `amount` field with the original handler. | Read `amount_cents` in the corrected handler and confirm the order is created. |
| 🔴 Checkout failed | 🟠 Failure reproduced | 🟢 Order created |

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AnasNihal/Home-client-worker">Olton ↗</a></h3>
<p><strong>Home services marketplace</strong></p>
<p><code>React</code> <code>Django</code> <code>Stripe</code></p>
<p>I built the booking flow across three roles. Customers can pay through Stripe or choose to pay later. Workers update job status, and administrators can trace bookings and payments through the dashboard.</p>
<p><a href="https://github.com/AnasNihal/Home-client-worker/tree/HEAD/back-end/HomeApp">Explore the Django API</a> · <a href="https://github.com/AnasNihal/Home-client-worker/blob/HEAD/back-end/HomeApp/tests.py">Read the tests</a> · <a href="https://github.com/AnasNihal/Home-client-worker/actions">View CI runs</a></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AnasNihal/aegis-orchestration-engine">Aegis ↗</a></h3>
<p><strong>Local AI orchestration</strong></p>
<p><code>Python</code> <code>FastAPI</code> <code>Ollama</code></p>
<p>I'm building a Python engine that separates model selection from tool execution. The engine checks tool permissions and validates inputs. Mocked provider tests let you explore the behavior without downloading a model.</p>
<p><a href="https://github.com/AnasNihal/aegis-orchestration-engine/tree/HEAD/src/aegis_engine">Explore the engine</a> · <a href="https://github.com/AnasNihal/aegis-orchestration-engine/blob/HEAD/tests/test_tools.py">Read the tool tests</a></p>
</td>
</tr>
</table>

| More projects | Engineering focus |
| --- | --- |
| [Eco Connect](https://github.com/AnasNihal/Eco-connect) | Real-time chat in Next.js. Supabase delivers message updates and tracks typing, while LiveKit handles calls. |
| [Mation](https://github.com/AnasNihal/mation) | An Instagram automation prototype that connects comment triggers to messaging rules using TypeScript and Prisma. |
