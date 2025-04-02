```
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": {
          "type": "grafana",
          "uid": "-- Grafana --"
        },
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "id": 7,
  "links": [],
  "panels": [
    {
      "datasource": {
        "type": "prometheus",
        "uid": "ee6oqh4dixxxca"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisBorderShow": false,
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "barWidthFactor": 0.6,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "insertNulls": false,
            "lineInterpolation": "linear",
            "lineWidth": 1,
            "pointSize": 5,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "fieldMinMax": false,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 11,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "right",
          "showLegend": true
        },
        "tooltip": {
          "hideZeros": false,
          "mode": "multi",
          "sort": "none"
        }
      },
      "pluginVersion": "11.6.0",
      "targets": [
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_ambient_air_temp",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "M",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_air_fuel_ratio",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "A",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_boost",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "B",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_egt",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "C",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_engine_coolant_temperature",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "D",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_engine_oil_pressure",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "E",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_ext_temperature",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "F",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_intake_manifold_pressure",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "G",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_rollback",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "H",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_speed_gps",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "I",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_speed_obd",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "J",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_trip_distance",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "K",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_trip_distance_stored_in_vehicle_profile",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "L",
          "useBackend": false
        },
        {
          "datasource": {
            "type": "prometheus",
            "uid": "ee6oqh4dixxxca"
          },
          "disableTextWrap": false,
          "editorMode": "builder",
          "expr": "api_voltage_obd_adapter",
          "fullMetaSearch": false,
          "hide": false,
          "includeNullMetadata": true,
          "instant": false,
          "legendFormat": "{{description}} {{unit}}",
          "range": true,
          "refId": "N",
          "useBackend": false
        }
      ],
      "title": "Ratata mazafuka",
      "type": "timeseries"
    }
  ],
  "preload": false,
  "refresh": "",
  "schemaVersion": 41,
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "browser",
  "title": "RedBox Telemetry stream",
  "uid": "ae6s3nn1cx0cgb",
  "version": 20
}
```