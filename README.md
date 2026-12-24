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
                "90778169-e5b6-4ac9-a22b-0e112391e63d-3": {
                    "nodeId": "90778169-e5b6-4ac9-a22b-0e112391e63d-3",
                    "propositionId": "27c8c3df-1879-4db7-bb2d-3ba9cf5430f0",
                    "sentenceId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                    "predicateArgumentStructure": {
                        "currentId": 3,
                        "parentId": -1,
                        "isMainSection": true,
                        "surface": "進めてきた。",
                        "normalizedName": "進める",
                        "dependType": "D",
                        "caseType": "文末",
                        "isDenialWord": false,
                        "isConditionalConnection": false,
                        "normalizedNameYomi": "すすめる",
                        "surfaceYomi": "すすめてきた。",
                        "modalityType": "-",
                        "parallelType": "-",
                        "nodeType": 1,
                        "morphemes": [
                            "動詞,*,母音動詞,タ系連用テ形",
                            "接尾辞,動詞性接尾辞,カ変動詞,タ形",
                            "特殊,句点,*,*"
                        ]
                    },
                    "localContext": {
                        "lang": "ja_JP",
                        "namedEntity": "",
                        "rangeExpressions": {
                            "": {}
                        },
                        "categories": {
                            "": ""
                        },
                        "domains": {
                            "": ""
                        },
                        "knowledgeFeatureReferences": []
                    }
                },
                "90778169-e5b6-4ac9-a22b-0e112391e63d-2": {
                    "nodeId": "90778169-e5b6-4ac9-a22b-0e112391e63d-2",
                    "propositionId": "27c8c3df-1879-4db7-bb2d-3ba9cf5430f0",
                    "sentenceId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                    "predicateArgumentStructure": {
                        "currentId": 2,
                        "parentId": 3,
                        "isMainSection": false,
                        "surface": "分析を",
                        "normalizedName": "分析",
                        "dependType": "D",
                        "caseType": "ヲ格",
                        "isDenialWord": false,
                        "isConditionalConnection": false,
                        "normalizedNameYomi": "ぶんせき",
                        "surfaceYomi": "ぶんせきを",
                        "modalityType": "-",
                        "parallelType": "-",
                        "nodeType": 1,
                        "morphemes": [
                            "名詞,サ変名詞,*,*",
                            "助詞,格助詞,*,*"
                        ]
                    },
                    "localContext": {
                        "lang": "ja_JP",
                        "namedEntity": "",
                        "rangeExpressions": {
                            "": {}
                        },
                        "categories": {
                            "分析": "抽象物"
                        },
                        "domains": {
                            "分析": "科学・技術"
                        },
                        "knowledgeFeatureReferences": []
                    }
                },
                "90778169-e5b6-4ac9-a22b-0e112391e63d-1": {
                    "nodeId": "90778169-e5b6-4ac9-a22b-0e112391e63d-1",
                    "propositionId": "27c8c3df-1879-4db7-bb2d-3ba9cf5430f0",
                    "sentenceId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                    "predicateArgumentStructure": {
                        "currentId": 1,
                        "parentId": 2,
                        "isMainSection": false,
                        "surface": "ある",
                        "normalizedName": "有る",
                        "dependType": "D",
                        "caseType": "連格",
                        "isDenialWord": false,
                        "isConditionalConnection": false,
                        "normalizedNameYomi": "ある",
                        "surfaceYomi": "ある",
                        "modalityType": "-",
                        "parallelType": "-",
                        "nodeType": 1,
                        "morphemes": [
                            "動詞,*,子音動詞ラ行,基本形"
                        ]
                    },
                    "localContext": {
                        "lang": "ja_JP",
                        "namedEntity": "",
                        "rangeExpressions": {
                            "": {}
                        },
                        "categories": {
                            "": ""
                        },
                        "domains": {
                            "": ""
                        },
                        "knowledgeFeatureReferences": []
                    }
                },
                "90778169-e5b6-4ac9-a22b-0e112391e63d-0": {
                    "nodeId": "90778169-e5b6-4ac9-a22b-0e112391e63d-0",
                    "propositionId": "27c8c3df-1879-4db7-bb2d-3ba9cf5430f0",
                    "sentenceId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                    "predicateArgumentStructure": {
                        "currentId": 0,
                        "parentId": 3,
                        "isMainSection": false,
                        "surface": "太郎は",
                        "normalizedName": "太郎",
                        "dependType": "D",
                        "caseType": "未格",
                        "isDenialWord": false,
                        "isConditionalConnection": false,
                        "normalizedNameYomi": "たろう",
                        "surfaceYomi": "たろうは",
                        "modalityType": "-",
                        "parallelType": "-",
                        "nodeType": 1,
                        "morphemes": [
                            "名詞,人名,*,*",
                            "助詞,副助詞,*,*"
                        ]
                    },
                    "localContext": {
                        "lang": "ja_JP",
                        "namedEntity": "PERSON",
                        "rangeExpressions": {
                            "": {}
                        },
                        "categories": {
                            "": ""
                        },
                        "domains": {
                            "": ""
                        },
                        "knowledgeFeatureReferences": []
                    }
                }
            },
            "edgeList": [
                {
                    "sourceId": "90778169-e5b6-4ac9-a22b-0e112391e63d-2",
                    "destinationId": "90778169-e5b6-4ac9-a22b-0e112391e63d-3",
                    "caseStr": "ヲ格",
                    "dependType": "D",
                    "parallelType": "-",
                    "hasInclusion": false,
                    "logicType": "-"
                },
                {
                    "sourceId": "90778169-e5b6-4ac9-a22b-0e112391e63d-1",
                    "destinationId": "90778169-e5b6-4ac9-a22b-0e112391e63d-2",
                    "caseStr": "連格",
                    "dependType": "D",
                    "parallelType": "-",
                    "hasInclusion": false,
                    "logicType": "-"
                },
                {
                    "sourceId": "90778169-e5b6-4ac9-a22b-0e112391e63d-0",
                    "destinationId": "90778169-e5b6-4ac9-a22b-0e112391e63d-3",
                    "caseStr": "未格",
                    "dependType": "D",
                    "parallelType": "-",
                    "hasInclusion": false,
                    "logicType": "-"
                }
            ],
            "knowledgeBaseSemiGlobalNode": {
                "nodeId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                "propositionId": "27c8c3df-1879-4db7-bb2d-3ba9cf5430f0",
                "sentenceId": "90778169-e5b6-4ac9-a22b-0e112391e63d",
                "sentence": "太郎はある分析を進めてきた。",
                "sentenceType": 1,
                "localContextForFeature": {
                    "lang": "ja_JP",
                    "knowledgeFeatureReferences": []
                }
            },
            "deductionResult": {
                "status": false,
                "coveredPropositionResults": [],
                "havePremiseInGivenProposition": false
            }
        }
    ]
}' http://localhost:9102/execute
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
