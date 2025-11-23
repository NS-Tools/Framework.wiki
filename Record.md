# Introduction

Records are split into the following four files
- `DataAccess/Record.ts`: This is the main NetsuiteCurrentRecord and NetsuiteRecord implementation that supports client script records and server records. Main difference is client scripts don't support the `save()` method.
- `DataAccess/Sublist.ts`: This is the main Sublist implementation that gives access to record sublists.
- `DataAccess/FieldType.ts`: FieldTypes for decorating NetsuiteRecord class members with.
- `DataAccess/SublistFieldType.ts`: Sublist FieldTypes for decorating Sublist class members with.

# Creating a new record type
To create a new custom record type you need to create a new class that extends NetsuiteRecord, and provide a static override recordType() that returns the record key.

## Example
```typescript
import { NetsuiteRecord } from '../NST/DataAccess/Record';
import { FieldType } from '../NST/DataAccess/FieldType';

export class MyCustomRecordType extends NetsuiteRecord {
	static override recordType() { return 'record_id'}

	@FieldType.freeformtext
	custrecord_nst_message: string;
}
```

# Netsuite n/record vs Record implementation
```typescript
/**
 * Basic usage of pulling a Netsuite record using the native API, and looping over the line contents
 */
export namespace Netsuite {
    const order = record.load({
        type: record.Type.SALES_ORDER,
        id: 1234,
    });

    const notes: string = order.getValue({
        fieldId: 'custbody_notes',
    }) as string;

    log.debug('Notes', notes);

    const count = order.getLineCount({
        sublistId: 'item',
    });

    const itemInfo: ItemInfo[] = [];

    for (let x = 0; x < count; x++) {
        const item = order.getSublistValue({
            sublistId: 'item',
            fieldId: 'item',
            line: x,
        });
        const quantity = order.getSublistValue({
            sublistId: 'item',
            fieldId: 'quantity',
            line: x,
        });
        const model = order.getSublistValue({
            sublistId: 'item',
            fieldId: 'custcol_model',
            line: x,
        });

        itemInfo.push({
            item: Number(item),
            quantity: Number(quantity),
            model: String(model),
        });
    }
}

export namespace FrameworkBasicUsage {
    class SalesOrderSublist extends ItemSublist {
        @SublistFieldType.freeformtext
        custcol_model: string;
    }

    class SalesOrder extends SalesOrderBase {
        @FieldType.freeformtext
        custbody_notes: string;

        // Optional alias example, personal preference if you use them or not. When working with
        // legacy environments where naming may not be standardized this may be beneficial.
        @FieldType.alias('custbody_notes') notes: string;

        // Override the default item sublist with our environment specific one with model category
        @FieldType.sublist(SalesOrderSublist)
        item: Sublist<SalesOrderSublist>;
    }

    const order = new SalesOrder(1234);
    const notes: string = order.custbody_notes;
    const notes_alias: string = order.notes;
    log.debug('Notes', notes);
    log.debug('Notes via alias', notes_alias);
    const itemInfo: ItemInfo[] = [];


    for (const line of order.item) {
        const item = line.item;
        const quantity = line.quantity;

        itemInfo.push({
            item: item,
            quantity: quantity,
            model: line.custcol_model,
        });
    }
}

interface ItemInfo {
    item: number;
    quantity: number;
    model: string;
}
```