{
  "openapi": "3.0.1",
  "info": {
    "title": "OpenAPI definition",
    "version": "v0"
  },
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/rule": {
      "get": {
        "tags": [
          "rules-recommendations-controller"
        ],
        "summary": "Получить все рекомендации продуктов",
        "description": "Возвращает все продукты с примененными рекомендациями.",
        "operationId": "getAllRulesRecommendations",
        "responses": {
          "500": {
            "description": "Ошибка сервера.",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Product"
                  }
                }
              }
            }
          },
          "200": {
            "description": "Успешный ответ с коллекцией продуктов.",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Product"
                  }
                }
              }
            }
          }
        }
      },
      "post": {
        "tags": [
          "rules-recommendations-controller"
        ],
        "summary": "Создать рекомендации на основе продукта",
        "description": "Создает новые рекомендации на основе переданного продукта.",
        "operationId": "createRulesRecommendations",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/Product"
              }
            }
          },
          "required": true
        },
        "responses": {
          "400": {
            "description": "Некорректный запрос.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/Product"
                }
              }
            }
          },
          "201": {
            "description": "Рекомендации успешно созданы.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/Product"
                }
              }
            }
          }
        }
      }
    },
    "/management/clear-caches": {
      "post": {
        "tags": [
          "recommendations-controller"
        ],
        "summary": "Очистить кэши системы рекомендаций",
        "description": "Очищает кэши для обновления данных.",
        "operationId": "clearCaches",
        "responses": {
          "204": {
            "description": "Кэши успешно очищены."
          },
          "500": {
            "description": "Ошибка при очистке кэшей."
          }
        }
      }
    },
    "/userId": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "summary": "Получить информацию о пользователе",
        "description": "Возвращает информацию о пользователе на основе его имени.",
        "operationId": "getUserId",
        "parameters": [
          {
            "name": "userName",
            "in": "query",
            "description": "Имя пользователя",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Успешный ответ с информацией о пользователе.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/UserFromDb"
                }
              }
            }
          },
          "404": {
            "description": "Пользователь не найден.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/UserFromDb"
                }
              }
            }
          }
        }
      }
    },
    "/rule/stats": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "summary": "Получить статистику правил",
        "description": "Возвращает статистику правил из репозитория.",
        "operationId": "getStats",
        "responses": {
          "500": {
            "description": "Ошибка при получении статистики.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/StatsDto"
                }
              }
            }
          },
          "200": {
            "description": "Успешный ответ со статистикой.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/StatsDto"
                }
              }
            }
          }
        }
      }
    },
    "/rule/query": {
      "get": {
        "tags": [
          "rules-recommendations-controller"
        ],
        "summary": "Получить все рекомендации запросов",
        "description": "Возвращает все рекомендации запросов.",
        "operationId": "getAllQueryRecommendations",
        "responses": {
          "200": {
            "description": "Успешный ответ с коллекцией рекомендаций запросов.",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/QueryRecommendation"
                  }
                }
              }
            }
          },
          "500": {
            "description": "Ошибка сервера.",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/QueryRecommendation"
                  }
                }
              }
            }
          }
        }
      }
    },
    "/recommendations": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "summary": "Получить рекомендации для пользователя",
        "description": "Возвращает рекомендации на основе идентификатора пользователя.",
        "operationId": "get",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "Идентификатор пользователя",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Успешный ответ с рекомендациями.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/ModelJSon"
                }
              }
            }
          },
          "404": {
            "description": "Пользователь не найден.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/ModelJSon"
                }
              }
            }
          }
        }
      }
    },
    "/management/info": {
      "get": {
        "tags": [
          "info-controller"
        ],
        "summary": "Получить информацию о сервисе",
        "description": "Возвращает информацию о текущем состоянии сервиса.",
        "operationId": "getInfo",
        "responses": {
          "200": {
            "description": "Успешный ответ с информацией о сервисе.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/ServiceInfo"
                }
              }
            }
          },
          "500": {
            "description": "Ошибка сервиса.",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/ServiceInfo"
                }
              }
            }
          }
        }
      }
    },
    "/rule/{id}": {
      "delete": {
        "tags": [
          "rules-recommendations-controller"
        ],
        "summary": "Удалить рекомендации по идентификатору",
        "description": "Удаляет рекомендации по заданному идентификатору.",
        "operationId": "deleteRulesRecommendations",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "404": {
            "description": "Рекомендация не найдена."
          },
          "204": {
            "description": "Рекомендации успешно удалены."
          },
          "500": {
            "description": "Ошибка сервера."
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "Product": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64",
            "readOnly": true
          },
          "productName": {
            "type": "string"
          },
          "productId": {
            "type": "string",
            "format": "uuid",
            "readOnly": true
          },
          "productText": {
            "type": "string"
          },
          "rule": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/QueryRecommendation"
            }
          }
        }
      },
      "QueryRecommendation": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string"
          },
          "arguments": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "negate": {
            "type": "boolean"
          }
        }
      },
      "UserFromDb": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "firstName": {
            "type": "string"
          },
          "lastName": {
            "type": "string"
          }
        }
      },
      "Stats": {
        "type": "object",
        "properties": {
          "ruleId": {
            "type": "string",
            "format": "uuid"
          },
          "count": {
            "type": "integer",
            "format": "int32"
          }
        }
      },
      "StatsDto": {
        "type": "object",
        "properties": {
          "stats": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Stats"
            }
          }
        }
      },
      "ModelJSon": {
        "type": "object",
        "properties": {
          "user_id": {
            "type": "string"
          },
          "recommendationList": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Recommendation"
            }
          }
        }
      },
      "Recommendation": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "text": {
            "type": "string"
          }
        }
      },
      "ServiceInfo": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "version": {
            "type": "string"
          }
        }
      }
    }
  }
}