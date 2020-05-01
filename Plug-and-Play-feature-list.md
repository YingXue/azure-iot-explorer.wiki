
### Model resolution <br>
    ✔️ Resolve model definition from local folder
    ✔️ Resolve model definition from model repo
       ✔️ Resolve public model
       ❌ Resolve company model
       🚫 Resolove from connected device is no longer supported
    ✔️ Configure the order to resolve models

### Model data visualization
    ✔️ Render model definition retrieved in readonly editor
    ✔️ Render the list of components a PnP device implements
    ✔️ Render the list of readonly properties, writable properties, commands
    ✔️ Render forms for writable properties, commands
        ✔️ Support simple types
        ✔️ Support complex types including enum, object, map
            ❌ map in map (nested map)
        ✔️ Support reusable schema
        ✔️ Support semantic type for unit
        ❌ Render composition and inheritence

### Device interaction <br>
    ✔️ Render model id (the root interface a pnp device implements)
    ✔️ Populate property (readonly and writable) list with digital twin data
        ✔️ Value validation
    ✔️ Update writable property
        ✔️ Value validation
        ✔️ User friendly form
        ✔️ Copyable json patch data
        ✔️ Show writable property sync status
    ✔️ Invoke command
        ✔️ User friendly form
    ✔️ View telemetry
           ✔️ Show PnP telemetry enriched with model definition and validation
           ✔️ Show raw PnP telemetry
           ✔️ Retrieve telemetry from hub's default event hub endpoint
           ❌ Retrieve telemetry from custom endpoint
               *Note: Custom event hub is only supported in generic telemetry tab not in PnP


