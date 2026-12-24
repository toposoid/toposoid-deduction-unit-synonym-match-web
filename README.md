# toposoid-deduction-unit-synonym-match-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice provides the ability to identify and match the synonyms of the entered text with the knowledge graph. 

[![Unit Test And Build Image Action](https://github.com/toposoid/toposoid-deduction-unit-synonym-match-web/actions/workflows/action.yml/badge.svg?branch=main)](https://github.com/toposoid/toposoid-deduction-unit-synonym-match-web/actions/workflows/action.yml)

* API Image
  * Input
  * <img width="1023" src="https://github.com/toposoid/toposoid-deduction-unit-synonym-match-web/assets/82787843/952bb8c5-b5ab-4635-9500-a749a02af8c0">
  * Output
  * <img width="1020" src="https://github.com/toposoid/toposoid-deduction-unit-synonym-match-web/assets/82787843/33d060dd-9564-4fc6-bcf9-f2a67a792503">

  
## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x
* The following microservices must be running
    * scala-data-accessor-neo4j-web
    * scala-data-accessor-redis-web
    * neo4j

## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 32G of HDD(Total required Docker Image size)
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.

## Setup For Standalone
```bssh
docker-compose up
```

The first startup takes a long time until docker pull finishes.

## Usage
```bash
# Please refer to the following for information on registering data to try deduction.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-synonym-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-synonym-match-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "太郎はある調査を進めてきた。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []
            }            
        }
    ],
    "claimLogicRelation": [
    ]
}' http://localhost:9002/registerForManual

#Deduction
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-synonym-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-synonym-match-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-3": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "進めてきた。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "すすめてきた。",
            "normalizedNameYomi": "すすめる",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "進める",
            "currentId": 3,
            "morphemes": [
              "動詞,*,母音動詞,タ系連用テ形",
              "接尾辞,動詞性接尾辞,カ変動詞,タ形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
          "nodeId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-3",
          "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42"
        },
        "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-2": {
          "localContext": {
            "domains": {
              "分析": "科学・技術"
            },
            "categories": {
              "分析": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "分析を",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぶんせきを",
            "normalizedNameYomi": "ぶんせき",
            "parentId": 3,
            "isDenialWord": false,
            "normalizedName": "分析",
            "currentId": 2,
            "morphemes": [
              "名詞,サ変名詞,*,*",
              "助詞,格助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ヲ格"
          },
          "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
          "nodeId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-2",
          "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42"
        },
        "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "ある",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ある",
            "normalizedNameYomi": "ある",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "或る",
            "currentId": 1,
            "morphemes": [
              "連体詞,*,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "連体"
          },
          "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
          "nodeId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-1",
          "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42"
        },
        "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-0": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {
              "太郎": "PERSON"
            },
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "太郎は",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "たろうは",
            "normalizedNameYomi": "たろう",
            "parentId": 3,
            "isDenialWord": false,
            "normalizedName": "太郎",
            "currentId": 0,
            "morphemes": [
              "名詞,人名,*,*",
              "助詞,副助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "未格"
          },
          "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
          "nodeId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-0",
          "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-3",
          "sourceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-2",
          "logicType": "-",
          "caseStr": "ヲ格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-2",
          "sourceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-1",
          "logicType": "-",
          "caseStr": "連体"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-3",
          "sourceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-0",
          "logicType": "-",
          "caseStr": "未格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42",
        "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42",
        "sentence": "太郎はある分析を進めてきた。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": [],
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}' http://localhost:9102/execute
```

## Output
```json
[
  {
    "propositionId": "8c317dc2-f98f-4f12-b843-342e915df8b2",
    "sentenceId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42",
    "coveredPropositionEdges": [
      {
        "sourceNode": {
          "terminalSurface": "分析を",
          "terminalId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a675-9057-7352-91e2-a5fbc63bb1b7",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "",
                "featureType": 3,
                "similarity": -1
              },
              "nodeType": 1,
              "deductionUnit": "ClauseSynonymMatch",
              "nodeId": "分析_01a2a675-9058-77d6-9e71-9353f75b7ed9-2",
              "sentenceId": "01a2a675-9058-77d6-9e71-9353f75b7ed9",
              "isDenialWord": false,
              "caseNameOnEdge": "ヲ格"
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "進めてきた。",
          "terminalId": "ef23cc7f-cde6-468f-bf91-fe5e991a5c42-3",
          "isConfirmed": false,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a675-9057-7352-91e2-a5fbc63bb1b7",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "",
                "featureType": 4,
                "similarity": -1
              },
              "nodeType": 1,
              "deductionUnit": "ClauseSynonymMatch",
              "nodeId": "01a2a675-9058-77d6-9e71-9353f75b7ed9-3",
              "sentenceId": "01a2a675-9058-77d6-9e71-9353f75b7ed9",
              "isDenialWord": false,
              "caseNameOnEdge": "ヲ格"
            }
          ]
        }
      }
    ]
  }
]
```

## For details on Input Json
see below.
* ref. https://github.com/toposoid/toposoid-deduction-admin-web?tab=readme-ov-file#json-details



# Note
* This microservice uses 9102 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.
* The memory allocated to Neo4J can be adjusted with NEO4J_dbms_memory_heap_max__size in docker-compose.yml.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
