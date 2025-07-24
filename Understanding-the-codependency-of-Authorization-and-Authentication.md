# Backend Authorization Implementation Guide

## Overview

This document explains how authorization (authz) works internally in the backend component, specifically focusing on the namespace handler implementation.

## Core Components

### 1. Resource Policy Structure

We use a namespace handler to manage authorization through a Resource Policy. The policy is defined as:

```go
type ResourcePolicy struct {
    Verb      ResourceVerb  // Actions (create, get, update, list, etc.)
    Group     string
    Version   string
    Kind      string
    Namespace string        // Associated with the k8s raw object
    Name      string
}
```

**Key Points:**
- Only `Verb` and `Namespace` are important for our current authorization implementation
- `Verb` defines the actions that can be performed on a resource
- `Namespace` is associated with the Kubernetes raw object

### 2. Response Envelope Pattern

#### Type Definition
We use a [[Type Alias](https://go.dev/blog/alias-names)](https://go.dev/blog/alias-names) called `NamespaceListEnvelope` with a generic envelope structure:

```go
type Envelope[D any] struct {
    Data D `json:"data"`
}
```

#### Namespace Model vs Kubernetes Object
**Important Distinction:** Our custom Namespace model is different from the raw Kubernetes `corev1.Namespace` object.

- **Kubernetes Object**: Contains complex fields (metadata, status, labels, annotations, etc.)
- **Our Model**: Simplified domain representation that only uses the name component

```go
func NewNamespaceModelFromNamespace(ns *corev1.Namespace) Namespace {
    return Namespace{
        Name: ns.Name,
    }
}
```

#### Generated JSON Structure
The envelope creates a consistent response format:

```json
{
  "data": [
    {"name": "namespace-1"},
    {"name": "namespace-2"},
    {"name": "namespace-3"}
  ]
}
```

#### Benefits of the Envelope Pattern
- **Consistent API Structure**: All API responses follow the same pattern
- **Type Safety**: Ensures responses contain the correct data type (`[]models.Namespace`)
- **Documentation**: Clear API return types for Swagger documentation
- **Future Extensibility**: Can include metadata, pagination info, etc.

## Authorization Flow

### 1. Policy Creation and Authentication
```go
// Create response envelope and send JSON response
responseEnvelope := &NamespaceListEnvelope{Data: namespaces}
a.dataResponse(w, r, responseEnvelope)
```

### 2. Authorization Check
```go
if success := a.requireAuth(w, r, authPolicies); !success {
    return
}
```

This creates our custom auth Resource Policy instance and uses an `if` block to authenticate against the custom auth policies.

### 3. Repository Integration

#### App Structure
The `App` struct serves as the main application container for the REST API server:

```go
type App struct {
    Config               *config.EnvConfig          // Application configuration
    logger               *slog.Logger               // Structured logger
    repositories         *repositories.Repositories // Data access layer
    Scheme               *runtime.Scheme            // Kubernetes API scheme
    StrictYamlSerializer runtime.Serializer         // YAML serializer for K8s objects
    RequestAuthN         authenticator.Request      // Authentication handler
    RequestAuthZ         authorizer.Authorizer      // Authorization handler
}
```

**What App Represents:**
- The central orchestrator containing all dependencies and configuration
- The REST API server itself for workspace management
- Handles HTTP requests and translates them into Kubernetes operations

#### Namespace Retrieval
```go
namespaces, err := a.repositories.Namespace.GetNamespaces(r.Context())
```

**Component Breakdown:**
- `a`: Pointer to the App instance
- `repositories`: Container holding all repository implementations
- `Namespace`: Repository responsible for namespace-related operations
- `GetNamespaces`: Method to retrieve namespaces
- `r.Context()`: HTTP request context for request-scoped operations

**Purpose:** This call retrieves namespaces while maintaining request context for proper timeout and cancellation handling.

## Complete Flow Summary

1. **Policy Setup**: Create Resource Policy with required `Verb` and `Namespace`
2. **Authentication**: Validate request against custom auth policies
3. **Data Retrieval**: Fetch namespaces using repository pattern with request context
4. **Response Formatting**: Wrap data in envelope structure
5. **JSON Response**: Send formatted response or log errors

### Final Response Handling
```go
// Parse namespaces into response envelope
responseEnvelope := &NamespaceListEnvelope{Data: namespaces}

// Write JSON response (200 status) or log errors
a.dataResponse(w, r, responseEnvelope)
```

The `dataResponse` method handles the final JSON serialization and HTTP response writing, ensuring consistent error handling and logging throughout the application.