# FastAPI to Axum Skill for Humans and Agents Review Checklist

Use this checklist during code review, design review, or migration planning.

- Are handlers using the right extractors for path, query, body, and state?
- Is request validation clearly separated from domain logic?
- Are error responses explicit and reviewable?
- Is shared state intentional and minimal?
- Would this service still be understandable if the FastAPI source disappeared tomorrow?
