# Add wallbox adapter

This guide explains how to add support for a new wallbox type to `echarge-report`. We'll use `OpenWB` as an example.

## Step 1: Create the Adapter Implementation

Create a new file in `pkg/wallbox/` (e.g., `openwb_adapter.go`). Your adapter must implement the `Adapter` interface defined in `adapter.go`.

```go
package wallbox

import (
	"echarge-report/pkg/config"
	"fmt"
	"github.com/spf13/viper"
)

type openwbAdapter struct {
	apiUrl string
}

func newOpenWBAdapter() *openwbAdapter {
	return &openwbAdapter{
		apiUrl: viper.GetString(config.KeyWallboxOpenWBApiUrl),
	}
}

func (a *openwbAdapter) GetType() string {
	return TypeOpenWB
}

func (a *openwbAdapter) FetchChargingData(fromMs, toMs int64) (*ChargingResponse, error) {
	// Implementation to fetch historical data
	return &ChargingResponse{}, nil
}

func (a *openwbAdapter) GetStatus() (*Status, error) {
	// Implementation to fetch current status
	return &Status{
        VehicleState: "Charging",
        // ...
    }, nil
}
```

## Step 2: Define Configuration Keys

Create a new file in `pkg/config/` (e.g., `openwb.go`) to store the configuration keys.

```go
package config

const (
	KeyWallboxOpenWBApiUrl = "wallbox.openwb.apiUrl"
)
```

## Step 3: Register in Factory

Update `pkg/wallbox/factory.go` to include the new type.

1. Add the constant:
   ```go
   const (
       TypeGoE = "goe"
       TypeOpenWB = "openwb" // New
   )
   ```
2. Update `SupportedTypes()`:
   ```go
   func SupportedTypes() []string {
       return []string{
           TypeGoE,
           TypeOpenWB, // New
       }
   }
   ```
3. Update `NewAdapterByType()`:
   ```go
   func NewAdapterByType(wallboxType string) (Adapter, error) {
       switch wallboxType {
       case TypeGoE:
           return newGoeAdapter(), nil
       case TypeOpenWB:
           return newOpenWBAdapter(), nil // New
       // ...
       }
   }
   ```

## Step 4: Update Documentation

### Configuration Wiki

Add the new parameters to the `Configuration` page in the wiki.

```markdown
## OpenWB Settings (Nested under `wallbox.openwb`)

| Parameter / Key         | Requirement  | Description                |
| ----------------------- | ------------ | -------------------------- |
| `wallbox.openwb.apiUrl` | **Required** | The URL to your OpenWB API |
```

### Example `config.yml`

Add the new section to the [config.yml](Configuration.md#example-configyml).

```yaml
wallbox:
  openwb:
    apiUrl: "http://192.168.1.100"
```

## Step 5: (Optional) Add Tests

Create `openwb_adapter_test.go` to verify your implementation using mocks or recorded API responses.
