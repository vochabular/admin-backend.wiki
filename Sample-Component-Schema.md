# Sample schema 

```javascript
{
  "content": [
    {
      "id": "712a42bb-f8ef-49f9-9e49-92bad0860393",
      "type": "dialogBox",
      "status": "toBeApproved",
      "data": {
        "title": {
          "id": "4b2dcf2b-e7bc-4714-9ce3-614056f2774e",
          "type": "text"
        },
        "entries": [
          {
            "id": "68f8413d-89bc-4ef0-861e-c1bee23d506e",
            "type": "image",
            "link": "BASE64ENCODED OR LINK"
          },
          {
            "id": "4b2dcf2b-e7bc-4714-9ce3-614056f2774e",
            "type": "bubble",
            "entries": [
              {
                "id": "f2221806-052c-4c26-a323-325ebb49fef4",
                "type": "dialogItem",
                "person": {
                  "id": "71256da7-e3eb-4f08-8127-150d2eed7bfc",
                  "type": "text"
                },
                "textItems": [
                  {
                    "id": "bfefef68-3dff-439c-9a24-8b688fa8ed44",
                    "type": "text"
                  },
                  {
                    "id": "60249494-675f-44b7-ba6b-62cfb521c585",
                    "type": "text"
                  },
                  {
                    "id": "b41c3076-c752-42ec-abf2-bfbafc66034b",
                    "type": "text"
                  }
                ]
              },
              {
                "id": "f2221806-052c-4c26-a323-325ebb49fef4",
                "type": "dialogItem",
                "person": {
                  "id": "56612c89-440d-4390-a9de-bbcc368b75e8",
                  "type": "text"
                },
                "textItems": [
                  {
                    "id": "e74f7ad4-bbd9-4d06-88e2-f224e963f73d",
                    "type": "text"
                  }
                ]
              }
            ]
          }
        ]
      }
    },
    {
      "id": "",
      "type": "exercise",
      "data": {}
    }
  ],
  "translations": [
    {
      "id": "ed190bd3-4a7f-4b70-ac56-10c96e4777e4",
      "language": "en",
      "textId": "4b2dcf2b-e7bc-4714-9ce3-614056f2774e",
      "translation": "HELLO WORLD",
      "state": "needsReview"
    },
    {}
  ]
}
```