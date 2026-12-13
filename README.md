# Hi, I'm Eric 👋

I'm transitioning into software engineering with a background in engineering, technical project management and leadership.

Currently, I'm pursuing a Master's degree in Practical Computer Science and building full-stack applications with a focus on mobile development, backend engineering and data-driven systems.

## Featured Project

### TravelBuddy

A full-stack mobile app for planning multi-stage journeys: stages with dates,
transportation, accommodation, activities, places to visit, budgets and
spendings, shown on interactive maps.

**Frontend:** React Native · Expo · TypeScript · Firebase · Google Maps  
**Backend:** Python · Flask · SQLAlchemy · PostgreSQL · Alembic · JWT  
**Quality:** pytest · Jest · Ruff · GitHub Actions  
**Deployment:** Render · Neon (serverless PostgreSQL) · EAS builds · Docker Compose for local development

Recent work:

- Simplified the domain model from two stage levels to one, with a data migration rehearsed against a copy of the production database
- Versioned schema migrations (Alembic) that run automatically on every deploy
- A service layer that keeps routes thin and lets several changes run in one transaction
- Resource-level authorization, covered by regression tests
- Moved production to free tiers (Render and Neon), with connection handling for a database that sleeps when idle

Next up: an offline mode for viewing trips without internet, AI-assisted suggestions for places to visit, and a trip planning agent.

- [TravelBuddy Frontend](https://github.com/Meilocora/TravelBuddy-frontend)
- [TravelBuddy Backend](https://github.com/Meilocora/TravelBuddy-backend)

## Technologies

**Languages:** Python · TypeScript · JavaScript · SQL  
**Frontend:** React Native · React · Expo  
**Backend:** Flask · REST APIs · SQLAlchemy · PostgreSQL · Alembic  
**Tools:** Git · GitHub Actions · pytest · Jest · Ruff · Firebase · Docker · Render · Neon
