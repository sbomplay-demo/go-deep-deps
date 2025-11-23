# Go Deep Dependencies Demo

## Purpose
Demonstrates Go modules with extremely deep dependency trees for SBOM analysis testing.

## What It Demonstrates
- **Deep dependency chains**: 10-15+ levels of transitive dependencies
- **Complex Go ecosystem**: AWS SDK, Kubernetes client, web frameworks, ORMs
- **Go modules ecosystem**: How Go packages create extensive dependency graphs

## Packages Included

### github.com/aws/aws-sdk-go (v1.49.13)
- **Depth**: 12-15+ levels
- **Why deep**: AWS SDK with 200+ service clients, retries, credentials, signing
- **Example chain**: aws-sdk-go → aws-sdk-go/aws → jmespath → various utilities

### github.com/gin-gonic/gin (v1.9.1)
- **Depth**: 10-12 levels
- **Why deep**: Web framework with routing, middleware, validation, rendering
- **Example chain**: gin → go-playground/validator → leodido/go-urn → various parsers

### github.com/prometheus/client_golang (v1.18.0)
- **Depth**: 10-12 levels
- **Why deep**: Prometheus metrics client with collectors, exposition formats
- **Example chain**: client_golang → prometheus/common → protobuf → various utilities

### github.com/sirupsen/logrus (v1.9.3)
- **Depth**: 8-10 levels
- **Why deep**: Structured logging library with formatters, hooks
- **Example chain**: logrus → golang.org/x/sys → various platform-specific packages

### github.com/spf13/cobra (v1.8.0)
- **Depth**: 10-12 levels
- **Why deep**: CLI framework with commands, flags, configuration
- **Example chain**: cobra → pflag → various utilities

### github.com/spf13/viper (v1.18.2)
- **Depth**: 12-15+ levels
- **Why deep**: Configuration management with multiple format parsers (JSON, YAML, TOML, etc.)
- **Example chain**: viper → fsnotify → yaml.v3 → toml → various parsers

### github.com/stretchr/testify (v1.8.4)
- **Depth**: 8-10 levels
- **Why deep**: Testing toolkit with assertions, mocking, suites
- **Example chain**: testify → testify/assert → yaml.v3 → various utilities

### go.uber.org/zap (v1.26.0)
- **Depth**: 10-12 levels
- **Why deep**: High-performance logging with encoders, sinks, sampling
- **Example chain**: zap → multierr → atomic → various utilities

### gorm.io/driver/postgres (v1.5.4) and gorm.io/gorm (v1.25.5)
- **Depth**: 10-12 levels
- **Why deep**: ORM with database drivers, connection pooling, migrations
- **Example chain**: gorm → jackc/pgx → various database and network utilities

### k8s.io/api (v0.29.0) and k8s.io/client-go (v0.29.0)
- **Depth**: 15+ levels
- **Why deep**: Kubernetes client libraries with extensive API types, REST client, auth
- **Example chain**: client-go → apimachinery → runtime → various k8s.io packages → grpc → protobuf

## Expected SBOM Characteristics
- **Total dependencies**: 100-200+ modules (direct + transitive)
- **Dependency depth**: Maximum 15-20 levels (especially with k8s)
- **Ecosystems detected**: Go
- **License variety**: Mix of Apache-2.0, MIT, BSD
- **Domain-based names**: Most packages use github.com, golang.org, k8s.io domains
- **Module paths**: Full import paths including domain and repository

## Go Modules Format
The `go.mod` file uses Go module syntax:
- `module`: Module path (unique identifier)
- `go`: Go language version
- `require`: Direct dependencies with semantic versions
- Transitive dependencies are managed automatically in `go.sum` (not needed for GitHub)

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse `go.mod`
4. Analyze with SBOM Play to see the full dependency tree

## Testing Notes
- Go dependency trees are typically cleaner than npm but can still be deep
- Kubernetes client libraries are known for extremely deep dependency trees
- AWS SDK includes many service-specific packages
- Configuration libraries (viper) pull in many parser dependencies
- GitHub Dependency Graph may take several minutes for k8s dependencies
- The actual module count increases significantly with k8s.io packages
- Many Go projects use replace directives (not included here for simplicity)

