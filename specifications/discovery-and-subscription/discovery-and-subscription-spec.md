# Discovery and Subscription

## Overview

This module lets a **Customer** find a cook nearby and subscribe to them. Per section 3 (Actors), the Customer's needs are to "Find a cook nearby, subscribe, flexibly skip, pause or redirect, and get fair treatment when things go wrong." The Discovery and Subscription module (requirement prefix SB) covers the first part of that need: browsing cooks that serve the customer's zone with their menu, diet tags, allergen tags and price; setting up an account with eater profiles; subscribing to a cook for a month; covering multiple eaters on one subscription; and claiming a one-time free trial meal.

## Requirements

- **SB-01** A customer can list cooks serving their zone, with menu, diet tags, allergen tags and price.
- **SB-02** A customer can set up an account with name, phone (mock OTP), address and **eater profiles** (diet, allergies).
- **SB-03** Cooks whose menu conflicts with any eater's allergen or diet must not be offered as a match.
- **SB-04** A customer can subscribe to a cook for a month. The payment up front covers the working days in the period at the cook's price (POL-13) and is posted to the ledger (5.9).
- **SB-05** A subscription can cover multiple eaters (POL-15).
- **SB-06** A new customer can claim one free trial meal. Eligibility follows POL-11. A repeat on phone or normalised address is rejected with a clear reason.

## Acceptance Criteria

- Given a customer with a peanut allergy, when they browse cooks, then no meal tagged with peanut is offered.
- Given phone P and address A already used for a trial, when a trial is requested with phone P and a different address, or with address A and a different phone, then the request is rejected.
- Given a month with 21 working days and a price of ₹100, when the subscription is purchased, then ₹2,100 is recorded as customer advance in the ledger.

## Related Policy Decisions

- **POL-11** **Free trial:** one free trial meal per person. Eligibility is checked on phone number **and** normalised delivery address. A repeat on either is denied.
- **POL-13** **Cook price changes:** a price change applies only to **new subscriptions and renewals**. A prepaid month keeps the price it was bought at.
- **POL-15** **Shared subscriptions:** one account may have 1 to N eaters. Each eater has their own diet and allergen profile. A meal must satisfy the **union** of all eaters' constraints. Portions count against the cook's capacity.

## Related Seed Data

From section 7 (Seed Data for Demo):

- A handful of customers, including one with a peanut allergy, one Jain eater, and one shared (flatmates) subscription.
