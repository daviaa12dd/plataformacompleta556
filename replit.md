# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking. Supports professional slug-based URLs (e.g., `/minha-empresa/form/cadastro-clientes`) with automatic slug generation and backward compatibility for UUID-based URLs. Legacy forms (using `type: radio/checkbox/select`) are automatically converted to the modern `FormElement[]` structure with proper welcome pages and pageBreaks when loaded in the editor, ensuring one question per page.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Leads Pipeline/Kanban:** Integrates form submissions and client data from WhatsApp into a multi-stage pipeline, automatically assigning labels and persisting client data across stages.
-   **Data Export System:** Allows exporting 46+ database tables to JSON or Excel (.xlsx) with metadata, individually or all at once.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Database Management:** Drizzle ORM for schema synchronization.
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file, or environment variables, with a defined priority for retrieval.
-   **Security:** SQL Injection prevention via Drizzle ORM, multi-tenant isolation for reads and writes through `tenantId` filtering and validation, and secure API endpoints.
-   **Supabase-Only Mode:** Application can run entirely on Supabase without local PostgreSQL tables, with fallback mechanisms for leads pipeline and credentials.
-   **Mobile Responsiveness:** Redesigned navigation, responsive form wizard, and adaptable admin pages with vertical stacking, horizontal scrolling for tables, and touch-friendly elements.

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.

## Key Documentation Files
-   **FORMULARIOS_SYSTEM.md:** Comprehensive documentation of the forms system including database schema, API endpoints, data flows, lead synchronization, Supabase integration, and multi-tenant security. This file is essential for understanding and maintaining the forms functionality.