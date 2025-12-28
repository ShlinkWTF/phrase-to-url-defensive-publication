# Phrase-Based URL Resolution System (Defensive Publication)

**Publication date:** 2025-12-28  
**Author:** Logan Rose  
**Project Names:** Shlink / Shlinkerate / Shlinkerator

---

## Purpose of This Document

This document is a defensive publication intended to place the following concepts into the public domain and establish prior art.

The goal is to prevent future patent claims on the described systems and methods by making them publicly available.

---

## Problem Addressed

Traditional URLs rely on:
- random strings, or
- arbitrary word combinations

These approaches are difficult for humans to remember, interpret, or verify.

There is a need for URL identifiers based on natural-language phrases that:
- are easy to recall,
- appear intentional rather than random, and
- reliably resolve to destination URLs.

---

## Core Concept

A system that generates URLs using natural-language phrases, rather than random characters or unrelated words. The phrases are intended to be understandable by humans when read or heard.

The phrase:
- follows basic grammatical structure, and/or
- passes semantic plausibility checks,

so that it reads as a coherent phrase to a human.

The phrase is then used as the URL slug that resolves to a destination URL.

---

## High-Level System Description

### 1. Phrase Generation
- Words are selected from predefined word lists.
- Words may be assigned grammatical roles (e.g., adjective, noun, verb).
- Numbers may be included alongside the selected words.
- The selected words and any included numbers are structured into natural-language phrases.
- Example phrase structures include, but are not limited to:
  - adjective + noun  
  - number + adjective + noun  
  - adjective + noun + verb  
  - number + adjective + noun + verb  
  - noun + verb + object  
  - noun + verb + number + object  

### 2. Grammar Validation
- The generated phrase is checked against simple grammatical rules.
- Invalid word and/or number combinations (e.g., conflicting parts of speech or syntactically invalid sequences) are rejected and regenerated.

### 3. Semantic Validation (Optional)
- Phrases may be evaluated for basic semantic plausibility.
- This may include:
  - removing nonsensical combinations,
  - favoring phrases that “sound natural” to humans,
  - assigning scores or rankings to candidate phrases.

### 4. Collision Handling
- If a generated phrase is already in use, the system:
  - ensures uniqueness of phrase-based identifiers,
  - generates a new phrase, or
  - modifies the phrase within defined rules.

### 5. URL Resolution
- The final phrase is stored and mapped to a destination URL.
- Requests to the phrase-based URL redirect the user to the destination.

---

## Example

A generated phrase such as:

funny-bike-rides

or:

23-hungry-monkeys

may resolve to:

https://example.com/some/long/url

The phrase is intended to be:
- readable,
- memorable, and
- distinguishable from opaque or non-meaningful URL identifiers.

---

## Implementation Notes

- The system may be implemented in software using any programming language.
- Phrase generation, grammar checks, and semantic checks may be rule-based, statistical, heuristic, or algorithmic.
- The invention is not limited to any specific language, dictionary, or word list.
- The number of words in the phrase may vary.

---

## Scope of Disclosure

This publication covers:
- phrase-based URL slugs,
- including multi-word natural-language identifiers,
- grammar-aware word selection, including the use of numbers,
- optional semantic validation for human readability,
- mapping such phrases to destination URLs.

This document is intentionally high-level and does not disclose proprietary optimizations, business logic, or future enhancements.

---

## Intent

This publication is made to:
- establish public disclosure,
- create prior art, and
- prevent exclusive patent claims on the described concepts.

---

## License / Use

The concepts described here are publicly disclosed.  
This document grants no exclusive rights and imposes no restrictions on use.
