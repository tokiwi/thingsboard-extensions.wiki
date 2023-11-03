```json
{
    "schema": {
        "type": "object",
        "properties": {
            "keyValuePairs": {
                "type": "array",
                "title": "Key-Value Pairs",
                "items": {
                    "type": "object",
                    "properties": {
                        "key": {
                            "type": "string",
                            "title": "Key"
                        },
                        "value": {
                            "type": "object",
                            "properties": {
                                "label": {
                                    "type": "string",
                                    "title": "Label"
                                },
                                "order": {
                                    "type": "number",
                                    "title": "Order"
                                }
                            }
                        }
                    },
                    "required": ["key", "value"]
                }
            }
        }
    },
    "form": [
        "keyValuePairs"
    ]
}
```