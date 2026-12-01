# Ontology (preview) tutorial

Source: Microsoft Learn. The six tutorial parts are combined below in their original order.

## Part 0: Introduction and environment setup

Source: [Ontology (preview) tutorial part 0: Introduction and environment setup](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-0-introduction)

This tutorial shows how to create your first ontology (preview) in Microsoft Fabric. You create ontology elements manually and with the help of the ontology agent, and bind them to data from multiple OneLake data sources. You enrich the ontology with additional metadata and information, and explore the completed ontology in the visual experience as well as through ontology agent queries.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

The example scenario for this tutorial is a fictional company called Lakeshore Retail. Lakeshore is a retail ice cream seller that keeps data on sales and refrigerator streaming data. In the tutorial, you create entity types like *Store*, *Products*, and *Sale*. You bind streaming data like refrigerator temperature from an eventhouse, and answer questions like: "What is the top product by revenue across all stores?"

### Prerequisites

- A [workspace](https://learn.microsoft.com/en-us/fabric/fundamentals/create-workspaces) with a Microsoft Fabric-enabled [capacity](https://learn.microsoft.com/en-us/fabric/enterprise/licenses#capacity). Use this workspace for all resources you create in the tutorial.
- The *Users can create ontology (preview) items* and *Users can create Fabric items* settings enabled on your Fabric tenant.

    A [Fabric administrator](https://learn.microsoft.com/en-us/fabric/admin/roles) can enable the settings in **OneLake catalog** > **Govern** > **Configurations** > [**Tenant settings**](https://learn.microsoft.com/en-us/fabric/admin/tenant-settings-index):

    [![Screenshot of enabling ontology in the admin portal.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/overview-tenant-settings/prerequisite-ontology.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/overview-tenant-settings/prerequisite-ontology.png#lightbox)

    [![Screenshot of enabling Fabric items in the admin portal.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/overview-tenant-settings/prerequisite-fabric-items.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/overview-tenant-settings/prerequisite-fabric-items.png#lightbox)

### Scenario

Lakeshore Retail is a multi-region retailer that sells general merchandise, perishable goods, and frozen products through stores supplied by regional distribution centers. Store operations teams need to maintain product availability without increasing waste, while frozen products must remain within safe storage temperatures throughout the retail cold chain.

This tutorial works toward one concrete operational outcome: *Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.*

With a robust ontology, the ontology agent can answer this question. Design an ontology that helps the agent understand that a frozen product is a type of product, what below safety stock and temperature exception mean, how products are stocked at stores, which refrigeration units operate at each store, how inbound shipments connect distribution centers to stores, and how the governed Power BI measure for on-shelf availability should be calculated.

The ontology in this tutorial connects operational signals, business definitions, governed metrics, and business relationships so that an agent can explain where intervention is needed and why.

#### Ontology

The Lakeshore Retail elements in this tutorial comprise the following ontology. Review the diagram to understand the entity types and relationships that are involved in the scenario.

[![Diagram showing entity types like Store, Shipment, and Product connected by relationships like deliversTo and stockedAt.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/scenario.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/scenario.png#lightbox)

### Download sample data

Download the contents of the **New experience** folder from ontology samples in GitHub: [Ontology samples](https://github.com/microsoft/fabric-samples/tree/main/docs-samples/iq/ontology/new-experience).

The sample data includes a set of CSV files containing static entity details about the Lakeshore Retail scenario and streaming data from its refrigerators, as well as a Power BI semantic model containing sales data.

### Prepare the lakehouse

Follow these steps to prepare the sample tutorial data in a lakehouse.

1. Start in your Fabric workspace. Use the **+ New item** button to create a new **Lakehouse** item.

    [![Screenshot of creating a new lakehouse item.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-new.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-new.png#lightbox)
2. For the lakehouse **Name**, enter *LakeshoreStaticDataLH*. For **Location**, select your workspace. Keep the **Lakehouse schemas** checkbox selected (default) and select **Create**.
3. The new lakehouse opens when it's ready. From the lakehouse ribbon, select **Get data > Upload files**.

    [![Screenshot of uploading files to the lakehouse.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-upload.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-upload.png#lightbox)
4. Upload **all except one of the sample CSV files** to your lakehouse. Don't upload *refrigeration_telemetry.csv* (you upload this file to eventhouse instead in a later step), or *SalesReport.pbix* (you import this data through the ontology agent in a later step).
5. Expand the **Files** folder in the Explorer to view your uploaded files. Next, load each file to a delta table.

    For each file, select **...** next to the file name, then **Load to Tables > New table**.

    [![Screenshot of the load to tables dialog in lakehouse.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-new-table.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-new-table.png#lightbox)

    Continue through the table creation dialog, keeping the default settings.

The lakehouse looks like the following image when you're done. The default table names reflect the file names in all lowercase.

[![Screenshot of the tables in the lakehouse.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-tables.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/lakehouse-tables.png#lightbox)

### Prepare the eventhouse

Follow these steps to upload the device streaming data file to a KQL database in an eventhouse.

1. In your Fabric workspace, select **+ New item** to create a new eventhouse called *LakeshoreTelemetryDataEH*. Fabric creates a default KQL database with the same name.
2. The eventhouse opens when it's ready. Open the KQL database by selecting its name in the explorer.

    [![Screenshot of the KQL database in the eventhouse.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-database.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-database.png#lightbox)
3. Next, create a new table called *RefrigerationTelemetry* that uses the *refrigeration_telemetry.csv* sample file as a source.

    In the menu ribbon, select **Get data > Local file**.

    [![Screenshot of the data source options for the database.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-get-data.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-get-data.png#lightbox)

    Create a **New table** called *RefrigerationTelemetry* and browse for the *refrigeration_telemetry.csv* file that you downloaded earlier.

    [![Screenshot of uploading the csv file and creating the table.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-get-data-table.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-get-data-table.png#lightbox)

    Continue through the table creation dialog, keeping the default settings.

When you're done, the KQL database shows the *RefrigerationTelemetry* table with data:

[![Screenshot of the table in the database.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-table.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/eventhouse-table.png#lightbox)

### Upload the semantic model

Finally, upload the sample semantic model to your workspace.

1. In your Fabric workspace, select **Import** > **Report, Paginated Report or Workbook** > **From this computer**.

    [![Screenshot of importing a report into a workspace.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/import.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/import.png#lightbox)

    Find the *SalesReport.pbix* file that you downloaded and select **Open**.
2. The report is visible in your workspace, and a semantic model is created with the same name.

    [![Screenshot of the report now visible in the workspace.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/workspace-semantic-model.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-0-introduction/workspace-semantic-model.png#lightbox)

## Part 1: Create an ontology

Source: [Ontology (preview) tutorial part 1: Create an ontology](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-1-create-ontology)

In this step of the tutorial, you create a new ontology (preview) item that represents the Lakeshore Retail scenario. Then you add entity types, data bindings, and relationships to build out the ontology.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

### Create ontology (preview) item

1. In your Fabric workspace, select **+ New item**. Search for and select the **Ontology (preview)** item.

    [![Screenshot of the ontology (preview) item.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/new-ontology.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/new-ontology.png#lightbox)
2. In the **New Ontology** dialog, enter a **Name** of *LakeshoreOntology*. Set the **Location** to your workspace. Select **Create**.

The ontology opens when it's ready.

[![Screenshot of empty ontology in Fabric item.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-blank.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-blank.png#lightbox)

> **Note**
>
> If you see an error that Fabric is unable to create the ontology (preview) item, ensure that all the required settings are enabled for your tenant, as described in the [Tutorial prerequisites](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-0-introduction?pivots=onelake#prerequisites).

Next, create entity types, data bindings, and relationships based on data from your lakehouse tables.

### Create entity types and data bindings

First, create entity types. Entity types represent types of objects in a business. After you create the entity types, create their properties by binding source data columns from the *LakeshoreStaticDataLH* lakehouse tables.

#### Add base entity type (Location)

1. On the **Home** tab of the top ribbon, select **+ Add** > **Entity type**.

    [![Screenshot of the Entity type option in the Home ribbon's Add menu.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-entity-type.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-entity-type.png#lightbox)
2. Enter *Location* for the entity type name and select **Add**.
3. The Location entity type appears on the configuration canvas.

    [![Screenshot of the new Location entity type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-entity-type.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-entity-type.png#lightbox)

##### Bind Location data

1. On the configuration canvas or the Explorer, select **...** next to the entity name and select **Bind data**.

    [![Screenshot of selecting Bind data for Location.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data.png#lightbox)
2. Select the plus (**+**) button next to **Data sources**, and then select **OneLake catalog**.
3. Find the data source in the OneLake catalog. Expand *LakeshoreStaticDataLH* > **Schemas** > *dbo* and select the *dimlocations* table. Confirm with **Select**.
4. The data source loads.

    [![Screenshot of the data source after it is loaded.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-source.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-source.png#lightbox)
5. Select **Properties** under **Entity type**. The columns from the *dimlocations* table automatically populate as proposed properties.

    [![Screenshot of properties automatically populated on the entity type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-properties.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-properties.png#lightbox)
6. Review the proposed properties. Use `LocationName` as the property name for the `Name` source column, as shown in the following screenshot. If a property already exists, select its name from the property name dropdown menu to reuse it instead of creating a duplicate. Select **Create** to save the data binding and return to the **Configure** page.
7. You see the **Configure** page of the entity type details. This page surfaces information about the entity type, including its properties and data bindings. View your configured data bindings.

    [![Screenshot of the data bindings in the Configure page.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-done.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/location-bind-data-done.png#lightbox)

Now the Location entity type is complete.

#### Add inherited entity type (Store)

Next, add an inherited entity type. The Store entity inherits from Location, which automatically gives it all of Location's properties.

1. Select **Home** in the breadcrumb above the **Configure** tab to return to the configuration canvas.

    [![Screenshot of returning home to the configuration canvas.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/home.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/home.png#lightbox)
2. On the **Home** tab of the top ribbon, select **+ Add** > **Entity type**.
3. Enter *Store* for the **Entity type name**. Expand **Additional configuration** and set **Choose entity to inherit from (optional)** to *Location*. Select **Add**.

    [![Screenshot of adding the Store entity type that inherits from Location.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-store.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-store.png#lightbox)
4. The Store entity type appears on the configuration canvas.
5. Select the Store entity type and select **Entity type > Open details**.

    [![Screenshot of opening entity type details for the Store entity type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-entity-type-details.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-entity-type-details.png#lightbox)
6. In the **Configure** tab, confirm that the Store entity type already has properties. These properties are inherited from the Location parent, but you still need to bind them to a source.

    [![Screenshot of the Store entity type's inherited properties.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-properties-unbound.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-properties-unbound.png#lightbox)

##### Bind Store data

1. Select **Bind data**.

    [![Screenshot of adding binding and properties to the Store entity type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-binding.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-binding.png#lightbox)

    The **Bind data** page opens.
2. Select the plus (**+**) button next to **Data sources**, and then select **OneLake catalog**. Expand *LakeshoreStaticDataLH* > **Schemas** > *dbo*, select *dimlocations*, and then select **Select**.
3. Select **Properties** under **Entity type**, and map the inherited properties to their source columns. Inherited property names and types are read-only; use the **Source column** selectors to set their bindings. Verify that `LocationName` maps to `dimlocations.Name`, and select **Create**.

    [![Screenshot of source columns in the data binding.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-binding-source-column.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-binding-source-column.png#lightbox)

    Saving returns you to the **Configure** page for the entity type.

Now the Store entity type is complete. Continue to the next section to create the rest of the entity types in the sample scenario.

#### Add other entity types

Start each entity type with **Home** > **+ Add** > **Entity type**, and follow the same steps that you used for Location and Store to create the entity types described in the following table. Add all of their source columns as properties.

| Entity type name | Inherits from | Data source table | Notes |
| --- | --- | --- | --- |
| Distribution Center | Location | *LakeshoreStaticDataLH* > *dimlocations* | |
| Product | | *LakeshoreStaticDataLH* > *dimproducts* | |
| Frozen Product | Product | *LakeshoreStaticDataLH* > *dimproducts* | |
| Perishable Product | Product | *LakeshoreStaticDataLH* > *dimproducts* | |
| Inventory | | *LakeshoreStaticDataLH* > *fact_inventory_positions* | |
| Supplier | | *LakeshoreStaticDataLH* > *dimsuppliers* | |
| Shipment | | *LakeshoreStaticDataLH* > *factshipments* | |
| Refrigeration Unit | | *LakeshoreStaticDataLH* > *dim_refrigeration_units* | |
| Refrigeration Telemetry | | *LakeshoreTelemetryDataEH* > *RefrigerationTelemetry* | This entity type uses the eventhouse table, not a lakehouse table, as its data source. |

When you finish, you see all the entity types listed in the **Explorer** in the configuration canvas.

[![Screenshot of the scenario entity types.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/all-entity-types.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/all-entity-types.png#lightbox)

#### Add Sale with the ontology agent

Finally, add one more entity type: Sale. Unlike the other entity types, Sale's source data is in a semantic model and has associated DAX measures. To bind this Sale data without having to recreate it manually, use the ontology agent.

1. Select **Home > Ontology agent** from the ribbon. The ontology agent opens in **Plan** mode.

    [![Screenshot of opening the ontology agent in Plan mode.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent.png#lightbox)
2. Send the following query: *Create a new entity type called Sale, bound to data in the Sales table from the SalesReport semantic model inside this workspace.*
3. The ontology agent reasons and creates a plan for adding the new entity type.

    [![Screenshot of the ontology agent's plan for adding the entity type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent-plan.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent-plan.png#lightbox)
4. Toggle to **Act** mode and send *Apply the entity type plan*.
5. The ontology agent adds the Sale entity type to the canvas.

    [![Screenshot of the ontology agent's success message and the Sale entity type added to the canvas.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent-sale.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/ontology-agent-sale.png#lightbox)
6. With the new Sale entity type highlighted, select **Entity type > Open details**.
7. Verify that **Properties** are populated and bound to the semantic model data source.

    [![Screenshot of the Sale entity properties.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/sale-details.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/sale-details.png#lightbox)
8. Scroll down to view the **Metrics** section and verify that two metrics are added. Ontology metrics are based on DAX measures from the semantic model source.

    [![Screenshot of the Sale entity metrics with two entries.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/sale-metrics.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/sale-metrics.png#lightbox)

Now you have all entity types for the scenario created and bound to source data.

### Create relationship types

Next, create relationship types between the entity types to represent contextual connections in your data.

#### Store operates Refrigeration Unit

1. Select the Store entity type from the **Explorer**.
2. On the **Home** tab of the top ribbon, select **+ Add** > **Relationship type**. With **Store** selected, you can also select **Entity type** > **+ Add** > **Relationship type**, as shown in the following screenshot.

    [![Screenshot of the Relationship type option in the Entity type ribbon's Add menu.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-relationship.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/store-add-relationship.png#lightbox)
3. Enter the following relationship type details and select **Add**.

    1. **Name**: *operates*
    2. **Origin entity type**: *Store*
    3. **Target entity type**: *Refrigeration Unit*

    [![Screenshot of entering relationship type details.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-new-relationship.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/add-new-relationship.png#lightbox)
4. The relationship appears on the semantic canvas. Select it to open the relationship details configuration.
5. Observe the sections of the configuration page:

    - **Origin entity type**: Lists details of the origin entity type (Store).
    - **Relationship name**: Sets the name of the relationship type (*operates*).
    - **Target entity type**: Lists details of the target entity type (Refrigeration Unit).

    [![Screenshot of the relationship type configuration.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-configuration.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-configuration.png#lightbox)
6. In the **Origin entity type** section, expand **Property 1** and select `LocationId`.

    In the **Target entity type** section, expand **Property 1** and select `StoreId`. These fields indicate that the `LocationId` on a Store can be matched to the `StoreId` on a Refrigeration Unit to relate them to each other.

    [![Screenshot of the details filled out in the relationship type configuration.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-configuration-done.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-configuration-done.png#lightbox)
7. **Save** the relationship type. You see a banner confirming that the ontology **Successfully updated the relationship type**. Select **Cancel** to close the configuration options.
8. You see the **Configure** page for the Store entity type, where the new relationship is visible in the **Relationships** section.

    [![Screenshot of the relationship type in the Configure page.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-done.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/relationship-done.png#lightbox)

Now the first relationship is complete. Continue to the next section to create the rest of the relationship types in the sample scenario.

#### Add other relationship types

Select **Home** in the breadcrumb to return to the configuration canvas. On the **Home** tab of the ribbon, select **+ Add** > **Relationship type** to add each relationship type.

Follow the same steps that you used for the first relationship type to create the relationship types described in the following table.

| Relationship type name | Origin entity type (Property) | Target entity type (Property) |
| --- | --- | --- |
| *operates* | Store (`LocationId`) | Refrigeration Unit (`StoreId`) |
| *deliversTo* | Shipment (`ToStoreId`) | Store (`LocationId`) |
| *occursAt* | Sale (`StoreId`) | Store (`LocationId`) |
| *stockedAt* | Inventory (`StoreId`) | Store (`LocationId`) |
| *originatesAt* | Shipment (`FromLocationId`) | Distribution Center (`LocationId`) |
| *forProduct* | Sale (`ProductId`) | Product (`ProductId`) |
| *stockedAtProduct* | Product (`ProductId`) | Inventory (`ProductId`) |
| *suppliedBy* | Product (`SupplierId`) | Supplier (`SupplierId`) |
| *contains* | Shipment (`ProductId`) | Product (`ProductId`) |
| *hasTelemetryReading* | Refrigeration Unit (`UnitId`) | Refrigeration Telemetry (`UnitId`) |

When you're done, the relationship types are visible on the configuration canvas.

[![Screenshot of the scenario relationship types.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/all-relationship-types.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-1-create-ontology/all-relationship-types.png#lightbox)

## Part 2: Enrich the ontology with additional data

Source: [Ontology (preview) tutorial part 2: Enrich the ontology with additional data](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-2-enrich-ontology)

In this tutorial step, you enrich your ontology by adding metadata to the entity type and its properties. You also create some ontology business rules. This information adds more domain context and operational information.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

### Add metadata

You can add metadata to entity types and to specific properties on the entity types. You can also add metadata to relationships.

#### Add entity type metadata

Metadata for entity types supports descriptions, synonyms, and additional metadata key-value pairs. Follow these steps to add that metadata to your entity types.

1. Select an entity type in the **Explorer**, and then select **Entity type > Open details**. The following screenshot shows Inventory selected.

    [![Screenshot of Inventory selected on the canvas with the Entity type tab available.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/store-view-entity-type-details.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/store-view-entity-type-details.png#lightbox)
2. For the Store metadata example, repeat the previous step for **Store**. On its **Configure** page, scroll down to the **Metadata** section and select **Edit**.
3. Enter the following **Description**: *Filtered locations binding where LocationType = STORE; priorityDefinition=Tier 1 stores require same-day response.*

    [![Screenshot of adding a metadata description to Store.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/store-metadata.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/store-metadata.png#lightbox)

    Select **Update**.
4. Use the same steps that you used for the Store entity type to add the entity type metadata described in the following table.

    | Entity type name | Metadata | Notes |
    | --- | --- | --- |
    | Distribution Center | **Description:** *Filtered locations binding where LocationType = DC.* | |
    | Frozen Product | **Description:** *Filtered items binding where StorageClass = FROZEN.* | |
    | Perishable Product | **Description:** *Filtered items binding where StorageClass = PERISHABLE.* | |
    | Inventory | **Additional metadata:** On-Shelf Availability % : On-shelf availability percentage is calculated by dividing the total ShelfAvailableUnits by the total ShelfCapacityUnits. If total ShelfCapacityUnits is zero, the result is blank to avoid division by zero.<br>Low On-Shelf Availability : On-Shelf Availability % less than 95 | Additional metadata is entered as key-value pairs. |
    | Sale | **Description** and **Synonyms** are already added to the entity type from the semantic model import. | Review the metadata that's already there (no need to add metadata manually). |

#### Add entity type property metadata

Metadata for properties supports descriptions and additional metadata key-value pairs, but not synonyms. Follow these steps to add metadata to properties on your entity types.

1. Start with Product > `ProductId`. Select the Product entity type, select **...**, and then select **Bind data**.

    [![Screenshot of opening the Product data bindings.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-bind-data.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-bind-data.png#lightbox)
2. Select **Properties** under **Entity type** in the left pane.
3. Next to the `ProductId` property, select **Metadata**.

    [![Screenshot of selecting metadata for the property.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-property-metadata.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-property-metadata.png#lightbox)
4. For **Description**, enter *Enterprise product identifier; not a supplier SKU or UPC.*

    [![Screenshot of entering metadata description for the property.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-property-metadata-edit.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/product-property-metadata-edit.png#lightbox)

    Select **Update**.
5. Select **Save**.
6. Use the same steps that you used for the Product > `ProductId` property to add the property metadata described in the following table.

    | Entity Type | Property | Metadata |
    | --- | --- | --- |
    | Refrigeration Telemetry | TemperatureC | **Description:** Temperature in Celsius. |
    | Inventory | InventoryStatus | **Description:** 0 is AT_RISK and 1 is HEALTHY. |

#### Add relationship metadata

Metadata for relationship types supports descriptions and additional metadata key-value pairs, but not synonyms. Follow these steps to add metadata to your relationship types.

1. Start with *Store operates Refrigeration Unit*. Select the Store entity in the **Explorer** to show it on the configuration canvas, and select the *operates* relationship connected to it to open the relationship configuration options.
2. Scroll down to the **Metadata** section. Select **Edit**.

    For **Description**, enter *Identifies the refrigeration equipment operating in a store.*

    [![Screenshot of adding a metadata description to the relationship type.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/relationship-metadata.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/relationship-metadata.png#lightbox)

    Select **Update**.
3. Use the same steps that you used for the *Store operates Refrigeration Unit* relationship type to add the relationship type metadata described in the following table.

    | Relationship type name | Source > target entity type | Metadata |
    | --- | --- | --- |
    | *deliversTo* | Shipment > Store | **Description:** *Identifies the store receiving the shipment.* |
    | *occursAt* | Sale > Store | **Description:** *Identifies where the sale occurred.* |
    | *stockedAt* | Inventory > Store | **Description:** *Represents an active store assortment and its current inventory position, not merely a historical sale.* |
    | *originatesAt* | Shipment > Distribution Center | **Description:** *Identifies the distribution center sending the shipment.* |
    | *forProduct* | Sale > Product | **Description:** *Identifies the item sold.* |
    | *stockedAtProduct* | Product > Inventory | **Description:** *The item is part of the store's active assortment and has a current inventory position there.* |
    | *suppliedBy* | Product > Supplier | **Description:** *Identifies the supplier responsible for the items.* |
    | *contains* | Shipment > Product | **Description:** *Identifies the item being replenished.* |
    | *hasTelemetryReading* | Refrigeration Unit > Refrigeration Telemetry | **Description:** *Identified sensor telemetry readings for refrigeration units.* |

### Add rules

Next, add some business rules that give more detail about day-to-day operations. Write rules in natural language and link them to entity types, properties, and relationship types so consumers (like AI agents) can discover these rules and use them to ground their responses.

1. On the **Home** tab of the top ribbon, select **+ Add** > **Rule**.

    [![Screenshot of the Rule option in the Home ribbon's Add menu.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules.png#lightbox)
2. Enter the following rule details:

    1. **Name:** Cold-chain exception
    2. **Definition:** *A frozen product has a cold-chain exception when the temperature of the refrigeration unit storing it remains above the product's maximum storage temperature for more than 20 minutes.*
    3. **Linked ontology elements:** Frozen Product, Refrigeration Unit

    Under **Linked ontology elements**, select **+ Add**. In the **Add elements** dialog, select these two entity types and then select **Save**.

    [![Screenshot of configuring rule details.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules-configure.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules-configure.png#lightbox)
3. Select **Create**. In the **Explorer**, expand **Rules** and select **Cold-chain exception** to review the saved rule.

    [![Screenshot of the saved Cold-chain exception rule selected in the Explorer.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules-done.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-2-enrich-ontology/rules-done.png#lightbox)
4. Select **Home** > **+ Add** > **Rule** from the top ribbon to add more rules. Add two rules with the following details:

    | Name | Definition | Linked concepts |
    | --- | --- | --- |
    | Inventory at risk | *A store inventory position is at risk when projected on-hand inventory falls below safety stock before the next scheduled delivery* | Store, Inventory |
    | Late replenishment | *A replenishment shipment is late when its estimated arrival is more than four hours after its scheduled arrival.* | Shipment |

## Part 3: Explore the ontology

Source: [Ontology (preview) tutorial part 3: Explore the ontology](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-3-preview-ontology)

In this tutorial step, explore your ontology in different ways. View the ontology in multiple canvas views, explore its entity instances, and explore the ontology's integrated graph.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

### Explore canvas views

The home configuration canvas of ontology contains three views: full ontology, neighborhood, and inheritance.

To switch views, select **Full ontology**, **Neighborhood**, or **Inheritance** in the upper-right corner of the canvas.

#### Full ontology

The **Full ontology** view of the canvas shows all entity types and relationships present in the ontology. Select an entity type from the **Explorer** to center it in the canvas window.

[![Screenshot of the full ontology canvas view.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-full-ontology.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-full-ontology.png#lightbox)

#### Neighborhood

The **Neighborhood** view of the canvas shows the modeled relationships of an entity type. Select an entity type from the **Explorer** to show it in the canvas along with related entity types.

[![Screenshot of the Neighborhood canvas view.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-relationship.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-relationship.png#lightbox)

#### Inheritance

The **Inheritance** view of the canvas shows the inheritance structure of entity types. Select an entity type from the **Explorer** to show it in the canvas along with its inheritance relationships.

[![Screenshot of the Inheritance canvas view.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-lineage.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/canvas-lineage.png#lightbox)

### Explore entity instances

When you bound data to your entity types in [part 1 of the tutorial](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-1-create-ontology), ontology automatically created instances of those entity types that map to the source data rows. View the entity instances with these steps:

1. Start in the Home configuration canvas of ontology. Select an entity type, and then select **Entity type > Open details** from the ribbon.

    [![Screenshot of opening entity type details from the Entity type ribbon.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/view-entity-type-details.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/view-entity-type-details.png#lightbox)
2. Open the **Instances** tab. You see a list of entity instances with data populated from the original lakehouse table data source. For example, the Inventory entity type instances have columns like `ProductId`, `OnHandQuantity`, and `ShelfAvailableUnits`.

    [![Screenshot of the Inventory instances.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/instances.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/instances.png#lightbox)

    > **Tip**
    >
    > If data bindings don't load, confirm that the source data tables exist with matching column names, and that your Fabric identity has data access.

### Explore ontology graph

Ontology comes with an optional built-in instance of [graph in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/graph/overview). This feature isn't required for your ontology to work, but you can set it up to add another option for viewing and exploring your ontology details.

This section shows how to create an optional materialized graph from your existing ontology by selecting eligible entities and relationships and materializing the projection. Then, utilize the materialized graph to explore and discover connected data insights.

#### Prepare the graph

1. Prepare data for graph visualization by defining an *entity type key* for each entity type. An entity type key shows which field uniquely identifies a row of sample data.

    > **Note**
    >
    > Entity types must have entity type keys defined to be eligible for graph projection.

    1. Select an entity type in the canvas and select **Entity type > Open details**.
    2. Select **Define entity type key**.

        [![Screenshot of selecting an entity type key.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/entity-type-key.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/entity-type-key.png#lightbox)
    3. Select the right key from the following table. Select **Save**.

        | Entity type | Entity type key |
        | --- | --- |
        | Location | `LocationId` |
        | Store | `LocationId` |
        | Distribution Center | `LocationId` |
        | Product | `ProductId` |
        | Frozen Product | `ProductId` |
        | Perishable Product | `ProductId` |
        | Sale | *skip* |
        | Inventory | `StoreId`, `ProductId` (multi-select) |
        | Refrigeration Unit | `UnitId` |
        | Shipment | `ShipmentId` |
        | Supplier | `SupplierId` |
        | Refrigeration Telemetry | *skip* |
    4. Repeat for each entity type that you plan to project, except the types marked *skip*.
2. Set up the graph instance. From the home canvas ribbon, select **Home > Manage > Graph**.

    [![Screenshot of opening the manage graph option from the ribbon.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/manage-graph.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/manage-graph.png#lightbox)
3. On **Review validation**, wait for validation to finish. Review the **Status** column, and select **Ineligible** for an entry to learn why it can't be projected. Select **Select entities**.
4. On **Choose what to project**, select the eligible entity types and expand them to select their relationships. The **Preview** pane shows the selected subgraph. Each entity type becomes a node type, and each relationship type becomes an edge type.

    [![Screenshot of a focused projection containing Product, Supplier, and suppliedBy.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/configure-graph.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/configure-graph.png#lightbox)

    The screenshot shows a focused Product and Supplier example. For the queries later in this tutorial, include Store, Product, Shipment, Supplier, and their connecting relationships.

    > **Note**
    >
    > Only delta tables from lakehouses or mirrored databases are supported. Sale and Refrigeration Telemetry use unsupported source types. Relationships also need a supported data binding with a single backing table. For example, you can use *dimproducts* as a mapping table for *suppliedBy*, mapping Product's `ProductId` to `ProductId` and Supplier's `SupplierId` to `SupplierId`. For more information, see [Create relationship types](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-create-relationship-types) and [Graph limitations](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-graph#limitations).

    Select **Continue**.
5. On **Projection summary**, review your selected entities and relationships. Select **Materialize**. Creating and loading the graph model might take several minutes.

    [![Screenshot of selecting to materialize the graph.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/materialize-graph.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/materialize-graph.png#lightbox)
6. Wait for **Materialization status** to show **Graph materialized** and a **Complete** refresh status.

#### Explore the graph

1. In your Fabric workspace, open the graph model associated with your ontology. In the graph model, select **Query > Query now**.

    [![Screenshot of Query now in the graph model Query menu.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/explore-graph.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/explore-graph.png#lightbox)
2. The graph queryset view opens. On the right side of the queryset, select the puzzle piece icon to expand the **Components** pane. The Components pane shows the list of nodes and edges that are available in your graph.

    [![Screenshot of the Components pane.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/graph-components.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/graph-components.png#lightbox)
3. Under **Nodes**, select **Store**, **Product**, and **Shipment**. Under **Edges**, select **Shipment_Store** and **Shipment_Product**. The nodes and relationships are added to the canvas.

    [![Screenshot of entities and relationships selected in the Components pane.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/graph-components-selected.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/graph-components-selected.png#lightbox)
4. Select **Path query** from the top ribbon and confirm the **Switch** when prompted. In this view, you can create complex path-finding queries.
5. Enter the following query details to search for nodes within two hops of the Seattle store's relationship with the supplier Cascade Fresh Products.

    - **Start node:** Store
    - **End node:** Supplier
    - **Filter start node:** *City = Seattle*
    - **Filter end node:** *SupplierName = Cascade Fresh Products*
    - **Max hops:** 2

    [![Screenshot of building a path query with a start node, direction, and end node.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/path-query.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/path-query.png#lightbox)
6. Select **Run query** to run the query and render the result in both the query result canvas and the path results pane.

    [![Screenshot of the path query results.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/path-query-results.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-3-preview-ontology/path-query-results.png#lightbox)

If you want, try more queries and [graph features](https://learn.microsoft.com/en-us/fabric/graph/overview) to explore the ontology further before continuing with the tutorial.

## Part 4: Use the ontology agent

Source: [Ontology (preview) tutorial part 4: Use the ontology agent](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-4-use-agent)

In this tutorial step, use the ontology agent to ask questions in natural language and get answers grounded in the ontology's definitions and bindings.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

### Get started with ontology agent

The [ontology agent (preview)](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-agent) is an AI-powered Copilot that helps you build and operate ontologies over the data in your Microsoft Fabric workspace by using a chat interface and natural language.

To access the ontology agent, select **Ontology agent** from the top ribbon in the home canvas. The agent opens in a pane on the right side of the screen.

[![Screenshot of opening the ontology agent from the ribbon.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/open-agent.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/open-agent.png#lightbox)

The agent opens in **Plan** mode by default. In Plan mode, the agent can query and explore the ontology, but it doesn't make any changes.

### Ask questions in natural language

Interact with the ontology agent to ask questions about the scenario in natural language.

Enter the following question in the ontology agent text box and send it: *Which frozen products are stocked at Tier 1 stores in the West?*

The agent reasons for a short time and then provides an answer from your ontology:

[![Screenshot of the agent listing three items in answer to the question.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/answer.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/answer.png#lightbox)

Explore the ontology further with the following queries, or create some of your own:

- Which of those inventory positions are below safety stock?
- Which affected stores had a qualifying refrigeration-temperature exception?
- What inbound shipments are expected for the affected products and stores?
- What is the on-shelf availability of frozen products for each store?
- Which of these stores have low on-shelf availability?
- Which of these stores have declining gross margin this month?
- Which of these stores have declining gross margin?

#### Answer scenario question

Use the agent to answer the major question of the Lakeshore Retail scenario: *Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.*

The agent considers your ontology and queries your data sources, then provides an answer to the question.

[![Screenshot of the agent listing two stores with columns containing the requested information.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/answer-main-scenario.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-4-use-agent/answer-main-scenario.png#lightbox)

## Part 5: Conclude and clean up resources

Source: [Ontology (preview) tutorial part 5: Conclude and clean up resources](https://learn.microsoft.com/en-us/fabric/iq/ontology/tutorial-5-conclusion)

In this tutorial, you modeled the Lakeshore Retail scenario, in which a multi-region retailer balances product availability, waste, and safe cold-chain operations across stores supplied by regional distribution centers. You created an ontology with bound data and contextual enrichment, explored it with the canvas, entity type, and graph views, and used the ontology agent to identify high-priority stores in the West that need intervention.

Next, delete the resources you created during the tutorial.

> **Important**
>
> This feature is in [preview](https://learn.microsoft.com/en-us/fabric/fundamentals/preview).

### Clean up resources

When you finish the tutorial, use the steps in this section to delete all the resources you created.

- Delete your Fabric workspace under **Workspace settings** > **Remove this workspace**. This action deletes everything inside the workspace, including the sample data lakehouse, eventhouse, semantic model, ontology (preview) item and its associated data and graph model.

    [![Screenshot of deleting a Fabric workspace.](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-5-conclusion/delete-workspace.png)](https://learn.microsoft.com/en-us/fabric/iq/ontology/media/tutorial-5-conclusion/delete-workspace.png#lightbox)
- Remove the sample data files you downloaded from your local machine.
