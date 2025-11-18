# test02.json - Documentation

## File Metadata
- **Path**: `absbox/tests/benchmark/china/out/test02.json`
- **Type**: json
- **Size**: 5,453 bytes
- **Lines**: 260
- **Encoding**: utf-8
- **Last Modified**: 2025-11-18T07:56:02.505378

## Original Source

```json
{
  "tag": "MDeal",
  "contents": {
    "dates": {
      "tag": "PreClosingDates",
      "contents": [
        "2021-03-01",
        "2021-05-01",
        null,
        "2060-12-01",
        [
          "2021-05-01",
          {
            "tag": "MonthEnd"
          }
        ],
        [
          "2021-06-26",
          {
            "tag": "DayOfMonth",
            "contents": 26
          }
        ]
      ]
    },
    "name": "\u56fa\u5b9a\u644a\u8fd8",
    "status": {
      "tag": "PreClosing",
      "contents": {
        "tag": "Amortizing"
      }
    },
    "pool": {
      "tag": "MultiPool",
      "contents": {
        "PoolConsol": {
          "assets": [
            {
              "tag": "Mortgage",
              "contents": [
                {
                  "originBalance": 120,
                  "originRate": {
                    "tag": "Fix",
                    "contents": [
                      "DC_ACT_365F",
                      0.0485
                    ]
                  },
                  "originTerm": 30,
                  "period": "Monthly",
                  "startDate": "2020-06-01",
                  "prinType": {
                    "tag": "Even"
                  },
                  "prepaymentPenalty": null,
                  "obligor": null,
                  "tag": "MortgageOriginalInfo"
                },
                120,
                0.08,
                10,
                null,
                {
                  "tag": "Current"
                }
              ]
            }
          ],
          "asOfDate": "2021-03-01",
          "issuanceStat": {},
          "futureCf": null,
          "futureScheduleCf": null,
          "extendPeriods": {
            "tag": "MonthEnd"
          }
        }
      }
    },
    "bonds": {
      "A1": {
        "bndName": "A1",
        "bndBalance": 100,
        "bndRate": 0.07,
        "bndOriginInfo": {
          "originBalance": 100,
          "originDate": "2020-01-03",
          "originRate": 0.07,
          "maturityDate": null
        },
        "bndInterestInfo": {
          "tag": "Fix",
          "contents": [
            0.08,
            "DC_ACT_365F"
          ]
        },
        "bndType": {
          "tag": "PAC",
          "contents": {
            "tag": "BalanceCurve",
            "contents": [
              [
                "2021-06-26",
                80
              ],
              [
                "2021-07-26",
                70
              ],
              [
                "2021-09-26",
                0
              ]
            ]
          }
        },
        "bndDuePrin": 0,
        "bndDueInt": 0,
        "bndDueIntOverInt": 0,
        "bndDueIntDate": null,
        "bndStepUp": null,
        "bndLastIntPayDate": null,
        "bndStmt": null,
        "tag": "Bond"
      },
      "B": {
        "bndName": "B",
        "bndBalance": 20,
        "bndRate": 0.0,
        "bndOriginInfo": {
          "originBalance": 100,
          "originDate": "2020-01-03",
          "originRate": 0.07,
          "maturityDate": null
        },
        "bndInterestInfo": {
          "tag": "Fix",
          "contents": [
            0.0,
            "DC_ACT_365F"
          ]
        },
        "bndType": {
          "tag": "Equity"
        },
        "bndDuePrin": 0,
        "bndDueInt": 0,
        "bndDueIntOverInt": 0,
        "bndDueIntDate": null,
        "bndStepUp": null,
        "bndLastIntPayDate": null,
        "bndStmt": null,
        "tag": "Bond"
      }
    },
    "waterfall": {
      "EndOfPoolCollection": [],
      "DistributionDay Amortizing": [
        {
          "tag": "AccrueAndPayInt",
          "contents": [
            null,
            "\u8d26\u623701",
            [
              "A1"
            ],
            null
          ]
        },
        {
          "tag": "PayPrin",
          "contents": [
            null,
            "\u8d26\u623701",
            [
              "A1"
            ],
            null
          ]
        },
        {
          "tag": "PayPrin",
          "contents": [
            null,
            "\u8d26\u623701",
            [
              "B"
            ],
            null
          ]
        },
        {
          "tag": "PayIntResidual",
          "contents": [
            null,
            "\u8d26\u623701",
            "B"
          ]
        }
      ]
    },
    "fees": {},
    "accounts": {
      "\u8d26\u623701": {
        "accBalance": 0,
        "accName": "\u8d26\u623701",
        "accType": null,
        "accInterest": null,
        "accStmt": null
      }
    },
    "collects": [
      {
        "tag": "Collect",
        "contents": [
          null,
          "CollectedInterest",
          "\u8d26\u623701"
        ]
      },
      {
        "tag": "Collect",
        "contents": [
          null,
          "CollectedPrincipal",
          "\u8d26\u623701"
        ]
      },
      {
        "tag": "Collect",
        "contents": [
          null,
          "CollectedPrepayment",
          "\u8d26\u623701"
        ]
      },
      {
        "tag": "Collect",
        "contents": [
          null,
          "CollectedRecoveries",
          "\u8d26\u623701"
        ]
      }
    ],
    "rateSwap": null,
    "currencySwap": null,
    "custom": null,
    "triggers": null,
    "liqProvider": null,
    "ledgers": null,
    "stats": [
      {},
      {},
      {},
      {}
    ]
  }
}
```

## High-Level Overview

This file is part of the AbsBox repository. It is a json file located at `absbox/tests/benchmark/china/out/test02.json`.



## Detailed Analysis

### Structure
- Total lines: 260
- File type: json

### Components
- **Type**: JSON object with 2701 characters

## Usage & Examples

This file can be used by importing or executing it according to its type (json).

## Performance & Security Notes

- File size: 5,453 bytes
- Consider the encoding (utf-8) when reading this file
- Review for any hardcoded credentials or sensitive information

## Related Files

This file is part of the repository structure. See the folder index for related files.

## Testing & Execution

Refer to the repository's test suite for usage examples and test cases.

---
*Generated by Repo Book Generator v1.0.0*
