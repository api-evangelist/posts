---
published: true
layout: post
title: 'What Does Settled Mean?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-does-settled-mean.png
date: '2026-12-26 21:00:00 +0000'
author: Kin Lane
tags:
  - Vocabulary
  - JSON-LD
  - Semantics
  - Fix Kits
---
Every API has a vocabulary, whether anyone wrote it down or not. There is a word for a customer, and a different word for an account, and somebody inside the company knows how they differ. There is a field called `status`, and one of its values is `settled`, and somebody knows exactly what that means and when it happens.

When those words live only in field names, every consumer guesses from the spelling. Two teams at the same company guess differently. A partner integrating with you guesses a third way. Nobody is wrong on purpose. They just weren't told.

Agents guess too, and they guess with a lot of confidence. Ask an agent to "find all the customers who paid last month" against an API where `customer`, `account` and `payer` are three different things, and it will pick one. If it picks wrong, the answer looks perfectly reasonable and is quietly incorrect. That is the worst kind of wrong.

## What the catalog sees

In the [APIs.io](https://apis.io) scoring run of November 21st, effectively every provider (100%, rounded) misses the check for publishing a vocabulary. 80% publish no JSON-LD context. 86% don't have a context that defines at least a handful of classes, and 87% don't have one that defines a meaningful set of properties.

So this is close to a blank page across the whole market. The words are there, in every API. The decision about what they mean almost never is.

## What good looks like

There are two steps, and the first one is the most useful.

The first is a published vocabulary. It is a plain list of the nouns your API uses, each with a one-line definition, and the values your important enumerations can take, each with what it means. That turns naming from an accident into a decision. When a new team adds an endpoint, they check the list before inventing a new word for an old idea.

The second is a JSON-LD context. It takes those same words and binds each one to a shared meaning. Your `customer` maps to a well-known class, like a schema.org Person or Organization, or to a term in your own namespace. Your `amount` maps to a property with a defined type. Now a partner, or an agent, can line your API up against their own model without reading every description by hand.

Neither of these changes your API. Not one field. They describe what is already there.

## Why it matters

These checks are worth 16 points on the Kin Score. But the reason to do them is the one above. As more of your traffic comes from software that reasons about your data instead of humans who read your docs, the meaning of your words becomes part of the contract. If you don't write it down, someone else's model will fill it in.

## The kit

The [Vocabulary & JSON-LD fix kit](https://kits.apievangelist.com/kits/vocabulary-and-json-ld/) covers both steps. It gives you the exact rules the scorer runs, including where it looks for each file and how many classes and properties count. It shows you how to pull the candidate words out of the contract you already have, how to write the definitions, and how to map them to shared terms. It includes a check so you know it passes before you publish. It takes a day or two.

A kit doesn't move a score. Publishing does, when the public pipeline reads it. Then ask for a re-check from your provider page.

If you have ever had a meeting about what a field means, that meeting should have produced a file. [Start with the kit](https://kits.apievangelist.com/kits/vocabulary-and-json-ld/).
