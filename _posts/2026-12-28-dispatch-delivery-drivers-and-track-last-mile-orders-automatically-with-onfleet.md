---
published: true
layout: post
title: 'Dispatch Delivery Drivers And Track Last-Mile Orders Automatically With Onfleet'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/dispatch-delivery-drivers-and-track-last-mile-orders-automatically-with-onfleet.png
date: 2026-12-28 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Onfleet
  - Last-Mile Delivery Operations Management
  - Order Fulfilment Management
  - Logistics Operations Management
  - Last Mile Delivery
  - Logistics
---

If you deliver things to customers, groceries, meals, prescriptions, furniture, you know the daily scramble: turning orders into delivery stops, deciding which driver takes what, and answering "where is my order?" all afternoon. [Onfleet](https://apis.io/providers/onfleet/) manages that, and it can be driven through an API, which is a way for your store, ordering system or an AI assistant to create deliveries, assign drivers and check status by making requests instead of retyping orders into a dispatch screen.

## What Onfleet does

[Onfleet](https://www.onfleet.com/) describes itself as an AI-powered last-mile delivery management platform. "Last mile" is the final leg, from your store or warehouse to the customer's door. Onfleet orchestrates fleet operations, dispatch, route optimization and the customer experience across your own drivers and outsourced delivery fleets, and its REST API covers tasks, workers, route plans, route optimization, orders, recipients, destinations, organizations and teams, and webhooks. Official SDKs are available in Python, Node.js, PHP, Java and Go, and the Onfleet Connect network links in outside couriers.

## What you can get done

### [Last-Mile Delivery Operations Management](https://apis.io/capabilities/last-mile-delivery-operations-management/)

In Onfleet a delivery stop is a task. The outcome here is that every order in your system becomes a trackable delivery without anyone retyping it.

- `POST /tasks` creates a delivery task with a destination and recipient.
- `POST /tasks/batch` creates many tasks in a single request, handy for the morning load.
- `GET /tasks/all` lists tasks created between two dates.
- `GET /tasks/{taskId}` gets the status of one task, which answers "where is my order?"
- `PUT /tasks/{taskId}` updates a task, such as its delivery window.

### [Order Fulfilment Management](https://apis.io/capabilities/order-fulfilment-management/)

An order ties a pickup and a dropoff together, for example a courier collecting from a restaurant and delivering to a home.

- `POST /taskOrders` creates a delivery order with a pickup and dropoff.
- `GET /taskOrders/{orderShortId}` shows the pickup and dropoff tasks on an order.
- `PUT /taskOrders/{orderShortId}` updates an order, such as its price.
- `POST /taskOrders/{orderShortId}/cancel` cancels an order not yet assigned.
- `POST /taskOrders/{orderShortId}/reject` rejects an order with a reason.

### [Logistics Operations Management](https://apis.io/capabilities/logistics-operations-management/)

Keep your driver roster current and know who is on the road.

- `GET /workers` lists delivery workers, including who is on duty right now.
- `POST /workers` adds a new driver.
- `GET /workers/{workerId}` shows one worker's phone number and team.
- `PUT /workers/{workerId}` changes a worker's phone or team.
- `DELETE /workers/{workerId}` removes a worker who has left.

## Workflows that put it together

A workflow is a recipe of several API calls in order that completes a whole job. Onfleet's include:

- [Auto-assign task](https://apis.io/arazzos/onfleet/onfleet-auto-assign-task-workflow/) creates a delivery with auto-assignment to a team, then confirms a driver picked it up.
- [Assign task to worker](https://apis.io/arazzos/onfleet/onfleet-assign-task-to-worker-workflow/) creates a delivery and gives it to a specific driver.
- [Dispatch team tasks](https://apis.io/arazzos/onfleet/onfleet-dispatch-team-tasks-workflow/) surveys unassigned deliveries, runs team auto-dispatch and checks what remains.
- [Build route plan](https://apis.io/arazzos/onfleet/onfleet-build-route-plan-workflow/) creates a route for a driver and adds stops to it.
- [Clone and force-complete task](https://apis.io/arazzos/onfleet/onfleet-clone-and-complete-task-workflow/) copies a delivery for a redelivery attempt and closes the original.

## Ask for it in plain language

Our conversational overlays map everyday questions to these operations, so an assistant knows which call answers which. These are the kinds of questions they cover:

- How do I create a delivery task with a destination and recipient?
- What is the status of a specific task?
- Which delivery workers are on duty right now?
- How do I cancel an order that hasn't been assigned yet?
- Can I create many tasks in a single request?

See one in the [Onfleet Destinations API phrasing overlay](https://apis.io/overlays/onfleet/onfleet-destinations-api-phrasing-overlay/).

## Getting started

Onfleet is a paid platform; the [pricing section of the APIs.io profile](https://apis.io/providers/onfleet/#pricing) lists a Launch plan Starting at $619/ mo. Begin with the [tasks reference](https://docs.onfleet.com/reference/tasks.md), then [create task](https://docs.onfleet.com/reference/create-task.md) and [list tasks](https://docs.onfleet.com/reference/list-tasks.md). Browse the [Onfleet profile on APIs.io](https://apis.io/providers/onfleet/), the [Tasks API](https://apis.io/apis/onfleet/onfleet-tasks-api/), the [Workers API](https://apis.io/apis/onfleet/onfleet-workers-api/) and the [Route Plans API](https://apis.io/apis/onfleet/onfleet-route-plans-api/).

If your dispatcher still types orders in by hand, connect your order system to the create-task call first and let the auto-assign workflow take it from there.
