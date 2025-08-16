# ULTRON Context Documentation

## Overview
This directory contains the complete technical documentation for ULTRON (Unified Life-Task Routine Optimization Network). The documentation is organized hierarchically to minimize context window usage while providing comprehensive implementation details.

## Quick Navigation

### Architecture & Design
- [System Overview](architecture/overview.md) - High-level architecture and component interaction
- [Database Schema](architecture/database-schema.md) - Complete PostgreSQL schema with relationships
- [MCP Tools](architecture/mcp-tools.md) - Model Context Protocol tool specifications
- [Security Model](architecture/security.md) - Authentication, encryption, and access control

### Feature Documentation
- [Calendar Sync](features/calendar-sync.md) - Private calendar implementation, event management
- [Meal Planning](features/meal-planning.md) - Weekly planning, recipe matching, grocery optimization
- [Recipe Management](features/recipe-management.md) - Recipe database, nutrition tracking, meal execution
- [Expense Tracking](features/expense-tracking.md) - Receipt OCR, categorization, reporting
- [Inventory Management](features/inventory-management.md) - Food and non-food tracking, expiry alerts

### Implementation Guides
- [Phase 1: MVP](implementation/phase1-mvp.md) - Core infrastructure setup ✅
- Phase 2: Calendar & Automation - *Coming in Week 3-4*
- Phase 3: Grocery Planning Core - *Coming in Week 5-6*
- Phase 4: Recipe & Meal Management - *Coming in Week 7-8*
- Phase 5: Expense & Document Processing - *Coming in Week 9-10*
- Phase 6: Intelligence & UI - *Coming in Week 11-12*

### Operations & Deployment
- [Deployment Guide](operations/deployment.md) - Docker setup, GPU configuration, networking ✅
- Backup & Restore - *Documentation coming soon*
- Troubleshooting - *Documentation coming soon*
- Monitoring - *Documentation coming soon*
- Updates - *Documentation coming soon*

## Document Conventions

### Priority Levels
- **Critical** ⚠️ - Security, data integrity, core functionality
- **Important** ⭐ - Key features, performance, user experience  
- **Standard** 📋 - Regular features and workflows
- **Future** 🔮 - Planned enhancements and ideas

### Code Examples
All code examples include:
- Language/framework context
- Required dependencies
- Error handling patterns
- Test coverage examples

### Cross-References
- Internal links use relative paths
- External dependencies are versioned
- API changes tracked in migration guides

## Usage Guidelines

### Role Clarification
- **ULTRON Agent**: The AI assistant powered by Qwen3-4B (text/agent) and DOT OCR 3B (vision)
- **Claude (Developer)**: The AI developer building and maintaining the ULTRON system
- **End User**: The human using ULTRON for personal productivity

### Model Architecture
- **Qwen3-4B**: Primary agent model for reasoning, tool calling, and thinking mode
  - 32K context window (expandable to 131K)
  - Advanced agent capabilities with thinking mode (`<think></think>` tags)
  - ~50-100 tokens/second on RTX 4070 Ti Super
- **DOT OCR 3B**: Specialized vision model for document processing
  - State-of-the-art OCR for receipts and documents
  - Handles images, PDFs, and scanned documents
  - ~20-30 images/minute processing speed

### For ULTRON Agent
The ULTRON agent won't access this repository. It will:
1. Use MCP tools to interact with the database and services
2. Process user requests through Qwen's agent capabilities
3. Use DOT OCR for document/image processing tasks
4. Execute tasks via the API and MCP framework

### For Claude (Developer)
When implementing new features or fixes:
1. Start with implementation phase guides
2. Reference architecture docs for system integration
3. Update documentation after completing milestones
4. Maintain test coverage and security standards

### For End Users
To get started with ULTRON:
1. Read README.md for installation instructions
2. Explore feature documentation for usage guides
3. Check troubleshooting section for common issues

## Update Protocol
1. Document changes during implementation
2. Archive completed phases when moving to next phase
3. Update cross-references
4. Version significant architecture changes

## Quick Links to Key Sections

### Most Accessed
- [API Endpoints](architecture/overview.md#api-endpoints)
- [Database Tables](architecture/database-schema.md#core-tables)
- [MCP Configuration](architecture/mcp-tools.md#configuration)
- [Meal Planning Workflow](features/meal-planning.md#weekly-workflow)
- [Security Settings](architecture/security.md#configuration)

### Development
- [Test Strategy](implementation/phase1-mvp.md#testing-strategy)
- [Git Workflow](operations/deployment.md#version-control)
- Debug Mode - *Coming soon*

### Operations
- Backup Schedule - *Coming soon*
- Performance Tuning - *Coming soon*
- Update Checklist - *Coming soon*