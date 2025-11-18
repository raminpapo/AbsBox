# test03.json - Documentation

## File Metadata
- **Path**: `absbox/tests/benchmark/china/out/test03.json`
- **Type**: json
- **Size**: 6,396 bytes
- **Lines**: 299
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
        "2021-10-15",
        null,
        "2060-12-01",
        [
          "2021-10-15",
          {
            "tag": "MonthEnd"
          }
        ],
        [
          "2021-11-26",
          {
            "tag": "DayOfMonth",
            "contents": 26
          }
        ]
      ]
    },
    "name": "Split the residual",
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
                    "tag": "Floater",
                    "contents": [
                      "DC_ACT_365F",
                      "LPR5Y",
                      0.01,
                      0.085,
                      {
                        "tag": "MonthEnd"
                      },
                      null,
                      null,
                      null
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
                180,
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
          "tag": "Sequential"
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
      "CleanUp": [
        {
          "tag": "LiquidatePool",
          "contents": [
            {
              "tag": "BalanceFactor",
              "contents": [
                1.0,
                0.0
              ]
            },
            "\u8d26\u623701",
            null
          ]
        },
        {
          "tag": "PayFeeResidual",
          "contents": [
            {
              "tag": "DuePct",
              "contents": 0.7
            },
            "\u8d26\u623701",
            "\u670d\u52a1\u5546\u8d39\u7528"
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
      ],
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
    "fees": {
      "\u670d\u52a1\u5546\u8d39\u7528": {
        "feeName": "\u670d\u52a1\u5546\u8d39\u7528",
        "feeType": {
          "tag": "FixFee",
          "contents": 25
        },
        "feeDueDate": null,
        "feeDue": 0,
        "feeArrears": 0,
        "feeLastPaidDay": null,
        "feeStart": "2021-10-15"
      }
    },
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

This file is part of the AbsBox repository. It is a json file located at `absbox/tests/benchmark/china/out/test03.json`.



## Detailed Analysis

### Structure
- Total lines: 299
- File type: json

### Components
- **Type**: JSON object with 3115 characters

## Usage & Examples

This file can be used by importing or executing it according to its type (json).

## Performance & Security Notes

- File size: 6,396 bytes
- Consider the encoding (utf-8) when reading this file
- Review for any hardcoded credentials or sensitive information

## Related Files

This file is part of the repository structure. See the folder index for related files.

## Testing & Execution

Refer to the repository's test suite for usage examples and test cases.

---
*Generated by Repo Book Generator v1.0.0*
