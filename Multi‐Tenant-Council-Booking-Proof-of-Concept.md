## Historical brief (February 2018)
Source: *Building a RESTful consumer* (27 Feb 2018), mid-schedule overview of the original PHP Booking Bug consumer.

The Council brief was to reduce footfall in the proposed new Civic Centre and put citizens in control through self-service triage: residents book appointments with officers from **different departments**. Electronic services were expected to be lean and data-driven.

The intended landscape was not a standalone booking site. Booking Bug (now JRNI) was to integrate with the council’s **JADU** platform:
- Continuum CMS for content
- Continuum XFP for online forms and digital services
- Continuum CXM for case management / light CRM, including an audit trail of communications and documents

Booking Bug was selected for appointments, events and smart queue management, described as an iCalendar RFC5545 scheduling implementation with a REST API. The 2018 task was a **post-purchase proof of concept**: show that Booking Bug could support current and future council booking projects by consuming availability, creating a basket, and persisting a checkout.

The report is explicit that **company and service are labels for department and specific service**. The implemented subset was availability, login, company, service, basket add-item, and checkout. Admin and Member APIs were called out as the next, more robust PoC and were out of scope then.

Implications for this work:
- The original requirement is council-wide departmental self-service, not a single diary.
- JADU/XFP/CXM integration remains a later integration surface, not part of this mocked PoC.
- The current plan (Baskets + Member + licensed Admin, multi-tenant configuration) is the “more robust POC” the 2018 report already pointed to.
- Prototype IDs and the `dev.council.bookingbug.com` host are historical only.

## Scope and working assumptions
- This is a **proof of concept**. There is no valid JRNI/BookingBug account. The account credentials used in the original app have now all expired. 
- Live keys, App IDs, passwords, and Google Maps keys in the 2017/18 source are treated as compromised. They have all been stripped from the working tree. Rotation of the real tenant is out of scope because those credentials are no longer held.
- The platform talks to a **contract-faithful JRNI v5 mock** derived from the published OpenAPI schemas for [Public](https://api-docs.jrni.com/v5/public_api), [Baskets](https://api-docs.jrni.com/v5/baskets_api), [Member](https://api-docs.jrni.com/v5/member_api#/Member_Booking), and [Admin](https://api-docs.jrni.com/v5/admin_api#/Service). The adapter is written against those contracts so a later real tenant is a host/credential switch, not a rewrite.
- “Client” is separated into `Tenant` (council/department using the platform), `BookingParty` (resident or group making a booking), and JRNI `Client` (the corresponding remote record in the mock).
- Any licensed tenant can configure a connection and one or more services without a code deployment. Unlicensed parties cannot use Admin.
- Each unrelated customer gets a separate basket, token, session, and audit trail. Attendees may be added to one booking party. Unrelated Customer 1 and Customer 2 never share a basket.
- The mock is the system of record for schedules, slots, clients, bookings, and purchases during the PoC. The platform stores configuration, remote identifiers, licences, RBAC, and audit data.
- Administration model **1.A**: central platform administrators control tenant onboarding, licensing, connections, and privileged operations. Department administrators may configure only services within departments explicitly assigned to them.
- Standard booking fields: department, meeting location (room number / room id), participants, date and time, plus optional reason, special needs, and caveats as configurable questions.
- **Primary stack: modern PHP** for the platform (JADU/XFP alignment from the 2018 brief). The JRNI adapter is host-switchable (`JRNI_BASE_URL` defaults to the local mock).

## Phase 0 — Contract and evidence intake
- Capture the published v5 OpenAPI/Postman artefacts (`public.json`, `baskets.json`, `member.json`, `admin.json`) as the mock’s source of truth.
- Note unknowns that a live tenant would later confirm: whether `App-Id` is required alongside OAuth Bearer, exact basket `Auth-Token` header name, and token lifetimes.
- No council hosting, identity-provider, or JRNI support-contact discovery is required for the PoC.

## Phase 1 — Historical mapping used as mock seed data
- Extract every company/service/resource ID and endpoint from the three variants. Canonical evidence starts with booking/bookingws/index.php, booking/bookingws/classes/Booking.php, and booking/bookingws/classes/Availability.php.
- Treat IDs `37000–37004` and services `48321–48352` as **historical placeholders**. The 2018 report confirms company = department and service = appointment type, but the “Acme” UI labels were never real department names.
- Seed the mock with illustrative departments that fit the standard model, for example Housing, Inspections, and Social Services, each with rooms, staff, services, and sample availability.
- Produce a mapping register that distinguishes recovered prototype IDs from invented PoC catalogue data.

## Phase 2b — JRNI v5 mock
- Implement a local mock that covers the PoC surface: OAuth `client_credentials` token, App-Id on requests, Public catalogue and availability, Baskets (create, add service item with datetime/person/resource, attendees, checkout, clear), Purchase by `long_id`, Member booking list/read/reschedule/cancel, and a bounded Admin subset (services, people, resources, sequences, slots, calendar events).
- Return HAL `_embedded` / `_links`, pagination (`page`, `per_page`, `total_entries`, next/back), JSON content type, and documented status codes including `401`, `403`, `404`, `409`.
- Issue a basket `Auth-Token` on first basket create/add-item and honour it for subsequent basket calls. Expire tokens so the client’s 401 path can be demonstrated.
- Enforce mock-side licence/admin denial for unauthenticated or unscoped admin calls so the platform’s 1.A gates can be tested end to end.
- Keep mock data isolated per mock company so two PoC departments cannot see each other’s bookings.

## Phase 3 — Multi-tenant configuration and domain design
- Define `Tenant`, `Department`, `ServiceConnection`, `Service`, `ResourceMapping`, `SchedulePolicy`, `BookingRule`, `FormDefinition`, `Branding`, `CredentialReference`, `RemoteEntityLink`, and `AuditEvent` schemas with versioning and effective dates.
- Standardise the booking model around department, service, meeting location/room resource, primary customer, attendees, assigned staff, date/time, reason, special needs, and caveats. Map configurable questions to JRNI fields without storing unnecessary sensitive data locally.
- Resolve tenants by trusted route/host plus server-side configuration—not by caller-supplied company IDs—and enforce tenant scope in every repository, cache key, job, log, and metric.
- Support configurable JRNI host, company/service/resource IDs, OAuth credential reference, locale/time zone, branding, eligibility questions, duration/capacity presentation, notice/cancellation windows, and notification templates.
- Treat mock availability as authoritative for the PoC. Local rules may filter slots but must be revalidated when adding to a basket.
- Build an onboarding/validation workflow that points a tenant at the mock host, reads the catalogue, maps services/rooms/staff, previews configuration, and requires central approval plus a valid licence before publishing.
- Define tenant-scoped RBAC and entitlements: central administrators manage tenants, licences, credential references, and policy; department administrators manage approved local services, locations, rules, and content; audit every privileged read and write.
- Enforce authorisation in the platform backend before any Admin API call. Secure login authenticates the council user. The backend obtains an OAuth Bearer token from the mock. Unlicensed users and departments never receive admin UI or admin API access.

```mermaid
flowchart LR
    Resident[ResidentOrStaff] --> Web[AccessibleBookingApp]
    Web --> Api[PlatformAPI]
    Api --> TenantConfig[TenantConfiguration]
    Api --> JrniAdapter[JRNIProviderAdapter]
    JrniAdapter --> MockJrni[JRNI_v5_Mock]
    MockJrni --> PublicApi[PublicAPI]
    MockJrni --> BasketApi[BasketsAPI]
    MockJrni --> PurchaseApi[PurchaseAPI]
    MockJrni --> MemberApi[MemberAPI]
    MockJrni --> AdminApi[AdminAPI]
    TokenProvider[OAuthTokenProvider] --> JrniAdapter
    Secrets[LocalPoCSecrets] --> TokenProvider
    Api --> Audit[AuditLog]
```

## Phase 4 — Replacement JRNI v5 client
- Create transport primitives that always send `Accept: application/json`, send JSON content type when a body exists, verify certificates, require TLS 1.2+, safely encode JSON, apply connect/request timeouts, and capture body, headers, request correlation ID, and HTTP status.
- Add typed failures for validation `400`, authentication `401`, permission `403`, missing resource `404`, method `405`, conflict `409`, media `415`, redirects, rate limiting if documented, and server/network failures. Retry only idempotent transient operations with bounded backoff.
- Implement HAL resource/link traversal and automatic bounded pagination using returned links and `total_entries`; validate links remain on the configured trusted JRNI host.
- Implement separate modules for Public, Basket, Purchase, Member, and Admin APIs behind one provider interface.
- Implement a backend-only OAuth client-credentials provider against the mock: cache below the two-hour lifetime, refresh on `401`, never expose Bearer tokens to the browser.
- Implement basket-token extraction from response headers, per-journey storage, expiry handling, and strict non-reuse across unrelated customers. Keep member, admin, basket, and purchase credentials as distinct types.
- Point the adapter at `JRNI_BASE_URL` (default: local mock). Contract-test against the mock using HAL, pagination, and error fixtures. Do not add live-tenant tests in this PoC.

## Phase 5 — PoC journeys
- Public booking: resolve licensed tenant/service, capture standard fields (department, location/room, participants, date/time, optional reason/special needs/caveats), fetch mock availability, create a basket, add the service item, checkout, show purchase/booking confirmation.
- Isolated customers: Customer 1 and Customer 2 each get a distinct basket and token. Demonstrate attendees on a single booking without merging unrelated customers.
- Member path (thin): list/read/cancel or reschedule an existing mock booking.
- Admin path (1.A): central admin creates a tenant, assigns a licence, maps department to mock company/services/rooms. Department admin configures only that department. An unlicensed user cannot open Admin or call Admin APIs.
- Demonstrate a second department configured through data, not a code fork.

## Phase 6 — PoC assurance
- Prove tenant isolation, department-admin boundaries, licence denial, basket-token isolation, slot conflict `409`, expired tokens `401`, pagination, and duplicate-submit behaviour against the mock.
- Keep accessibility and operational hardening proportionate to a PoC: usable keyboard/screen-reader journey on the booking form, structured logs, no secrets in logs.
- Production items (DPIA, penetration test, live JRNI cutover, council rollout) are explicitly out of scope until a real tenant exists.

## Deliverables
- Historical ID register plus PoC seed catalogue.
- Local JRNI v5 mock implementing the booking and admin surfaces above.
- JRNI v5 adapter with OAuth, basket tokens, HAL, pagination, and typed errors, switchable by base URL.
- Multi-tenant PoC app: public booking, thin member management, 1.A admin with licence gates, standard booking fields.