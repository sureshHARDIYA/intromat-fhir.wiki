# Practitioner

## Query Practitioner (single)
```
query Practitioner {
    Practitioner(_id: "5dca8d90dc0abf364025c245") {
        id
    }
}

```

## Query Practitioner (list)
```
query PractitionerList {
  PractitionerList {
    entry {
      resource {
        ...on Practitioner {
          id
          resourceType
          name { family }
        }
      }
    }
  }
}
```

## Mutation Create Practitioner
```

mutation PractitionerCreate {
  PractitionerCreate(resource: {
  resourceType: Practitioner,
  identifier: [
    {
      system: "http://www.acme.org/practitioners",
      value: "23"
    }
  ],
  active: true,
  name: [
    {
      family: "Careful",
      given: [
        "Adam"
      ],
      prefix: [
        "Dr"
      ]
    }
  ],
  address: [
    {
      use: "home",
      line: [
        "534 Erewhon St"
      ],
      city: "PleasantVille",
      state: "Vic",
      postalCode: "3999"
    }
  ],
  qualification: [
    {
      code: {
        coding: [
          {
            system: "http://terminology.hl7.org/CodeSystem/v2-0360/2.7",
            code: "BS",
            display: "Bachelor of Science"
          }
        ],
        text: "Bachelor of Science"
      },
      period: {
        start: "1995"
      }
    }
  ]
}
  ) {
    id
    resourceType
    name { family }
  }
}

```

## Mutation Update Practitioner
```
mutation PractitionerUpdate {
  PractitionerUpdate(id: "5dcbc549e51df012c84ff716", resource: {
  resourceType: Practitioner,
  name: [
    {
      family: "Namesen",
      given: [
        "Namie"
      ],
      prefix: [
        "Dr"
      ]
    }
  ],
}
  ) {
    id
    resourceType
    name { family }
  }
}

```

## Mutation Delete Practitioner
```
mutation PractitionerRemove {
    PractitionerRemove(id: "5dcbc549e51df012c84ff716") {
      id  
    }
}
```