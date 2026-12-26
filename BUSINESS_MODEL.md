# Business Model: FUTMINNA Campus Transit

## Project Overview

FUTMINNA Campus Transit is an open-source shuttle tracking
API and mobile client. It aims to help students locate campus
shuttles and help university transport teams manage routes.

## Strategy 1: Open-Core

The basic tracking API and mobile client would be open source.
Advanced features, such as fleet analytics, single sign-on
and administrative audit logs, could be sold commercially.

### Advantages
- Students and developers can use and improve the core.
- Universities can start with basic functionality at low cost.
- Paid features can generate revenue.

### Disadvantages
- Maintaining separate free and paid editions adds complexity.
- Universities with limited budgets may not buy upgrades.
- Restricting useful features could reduce community trust.

## Strategy 2: Managed SaaS

The project would remain open source, while the team offers
managed hosting, maintenance, training and technical support
for a recurring fee. Universities could also self-host.

### Advantages
- Universities can deploy without maintaining their own servers.
- Recurring fees can fund hosting and ongoing development.
- The community can still contribute to the core software.

### Disadvantages
- Hosting costs and service reliability become the team's
  responsibility.
- University procurement and payment delays may affect cash flow.
- Some universities may face connectivity or budget constraints.

## Suitability for Nigerian Universities

Open-Core offers a low entry cost, but paid features may be
difficult to justify where budgets are tight. Managed SaaS
reduces the need for local technical staff, although recurring
fees and internet access must be considered. A lightweight
mobile client and low-data updates would help users on
limited connections.

## Recommendation

We recommend Managed SaaS because universities can pay for
a working, supported service rather than proprietary features.
Start with a pilot at one campus, measure reliability and
usage, and expand to other universities when the service is
stable and funding is available.

## Revenue and Sustainability

- Charge universities an agreed annual hosting and support fee.
- Offer optional training and custom integrations.
- Set prices based on hosting costs, fleet size and support needs.
- Reserve revenue for maintenance, backups and development.
- Review costs and service quality with each university.

## Intellectual Property and Community Trust

Use a clear open-source license, such as Apache 2.0, for the
core code. Preserve copyright and license notices and respect
third-party dependencies. Publish contribution rules and
review changes openly. Keep student and shuttle location data
protected and separate from public source code. Charge for
hosting and support without taking away the community's
rights under the open-source license.