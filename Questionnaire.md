# Questionnaire

## Mutation Create

```
mutation QuestionnaireCreate {
  QuestionnaireCreate(resource: {
		resourceType: Questionnaire
    text: {
    status: "generated",
    div: "<div xmlns=\"http://www.w3.org/1999/xhtml\">\n      <pre>\n        <b>Birth details - To be completed by health professional</b>\n  Name of child: ____________________________________\n            Sex: __\n            \n  Neonatal Information\n    Birth Weight (kg): ___________\n    Birth Length (cm): ___________\n    Vitamin K given  : __\n             1st dose: ___________\n             2nd dose: ___________\n    Hep B given      : __\n      Date given     : ___________\n    Abnormalities noted at birth:\n      _______________________________________________\n      </pre>\n    </div>"
  },
  url: "http://hl7.org/fhir/Questionnaire/bb",
  title: "NSW Government My Personal Health Record",
  status: "draft",
  subjectType: [
    "Patient"
  ],
  date: "2013-02-19",
  publisher: "New South Wales Department of Health",
  jurisdiction: [
    {
      coding: [
        {
          system: "urn:iso:std:iso:3166",
          code: "AU"
        }
      ]
    }
  ],
  item: [
    {
      linkId: "birthDetails",
      text: "Birth details - To be completed by health professional",
      type: "group",
      item: [
        {
          linkId: "group",
          type: "group",
          item: [
            {
              linkId: "nameOfChild",
              text: "Name of child",
              type: "string"
            },
            {
              linkId: "sex",
              text: "Sex",
              type: "choice",
              answerOption: [
                {
                  valueCoding: {
                    code: "F"
                  }
                },
                {
                  valueCoding: {
                    code: "M"
                  }
                }
              ]
            }
          ]
        },
        {
          linkId: "neonatalInformation",
          text: "Neonatal Information",
          type: "group",
          item: [
            {
              linkId: "birthWeight",
              text: "Birth weight (kg)",
              type: "decimal"
            },
            {
              linkId: "birthLength",
              text: "Birth length (cm)",
              type: "decimal"
            },
            {
              linkId: "vitaminKgiven",
              text: "Vitamin K given",
              type: "choice",
              answerOption: [
                {
                  valueCoding: {
                    code: "INJECTION"
                  }
                },
                {
                  valueCoding: {
                    code: "INTRAVENOUS"
                  }
                },
                {
                  valueCoding: {
                    code: "ORAL"
                  }
                }
              ],
              item: [
                {
                  linkId: "vitaminKgivenDoses",
                  type: "group",
                  enableWhen: [
                    {
                      question: "vitaminKgiven",
                      operator: "exists",
                      answerBoolean: true
                    }
                  ],
                  item: [
                    {
                      linkId: "vitaminiKDose1",
                      text: "1st dose",
                      type: "dateTime"
                    },
                    {
                      linkId: "vitaminiKDose2",
                      text: "2nd dose",
                      type: "dateTime"
                    }
                  ]
                }
              ]
            },
            {
              linkId: "hepBgiven",
              text: "Hep B given y / n",
              type: "boolean",
              item: [
                {
                  linkId: "hepBgivenDate",
                  text: "Date given",
                  type: "date"
                }
              ]
            },
            {
              linkId: "abnormalitiesAtBirth",
              text: "Abnormalities noted at birth",
              type: "string"
            }
          ]
        }
      ]
    }
  ]
  })
  {
    id
  }
}
```

## Mutation Update

```
mutation QuestionnaireUpdate {
  QuestionnaireUpdate(id: "5cd41ba9cc13bd6fa4965bb0", resource: {
		resourceType: Questionnaire
    text: {
    status: "generated",
    div: "<div xmlns=\"http://www.w3.org/1999/xhtml\">\n      <pre>Lifelines Questionnaire 1 part 1\n  1. Do you have allergies?\n  2. General Questions:\n    2.a) What is your gender?\n    2.b) What is your date of birth?\n    2.c) What is your country of birth?\n    2.d) What is your marital status?\n    3. Intoxications:\n      3.a) Do you smoke?\n      3.b) Do you drink alcohol?</pre>\n    </div>"
  },
  url: "http://hl7.org/fhir/Questionnaire/f201",
  status: "active",
  subjectType: [
    "Patient"
  ],
  date: "2010",
  code: [
    {
      system: "http://example.org/system/code/lifelines/nl",
      code: "VL 1-1, 18-65_1.2.2",
      display: "Lifelines Questionnaire 1 part 1"
    }
  ],
  item: [
    {
      linkId: "1",
      text: "Do you have allergies?",
      type: "boolean"
    },
    {
      linkId: "2",
      text: "General questions",
      type: "group",
      item: [
        {
          linkId: "2.1",
          text: "What is your gender?",
          type: "string"
        },
        {
          linkId: "2.2",
          text: "What is your date of birth?",
          type: "date"
        },
        {
          linkId: "2.3",
          text: "What is your country of birth?",
          type: "string"
        },
        {
          linkId: "2.4",
          text: "What is your marital status?",
          type: "string"
        }
      ]
    },
    {
      linkId: "3",
      text: "Intoxications",
      type: "group",
      item: [
        {
          linkId: "3.1",
          text: "Do you smoke?",
          type: "boolean"
        },
        {
          linkId: "3.2",
          text: "Do you drink alchohol?",
          type: "boolean"
        }
      ]
    }
  ]
  })
  {
    id
  }
}
```

## Mutation Delete

```
mutation deleteQuestionnaire {
 	QuestionnaireRemove(id: "5cee8e42d77e8d5b06e24ce0")  {
    id
  }
}
```