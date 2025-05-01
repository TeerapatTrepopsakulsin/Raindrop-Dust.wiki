# Hourly Table Processing
1. Delete the latest hourly data
```sql
DELETE FROM hourly
ORDER BY ts DESC
LIMIT 1;
```
2. Insert the joined data from primary and secondary that have the binned timestamp later than the current latest hourly data
```sql
INSERT INTO hourly (ts, lat, lon, temp, temp_max, temp_min, hum,
                    weather_main, weather_con, wind_spd, cloud,
                    rain, light, aqi, pm1_0, pm2_5, pm10_0,
                    pm1_0_atm, pm2_5_atm, pm10_0_atm, pcnt_0_3,
                    pcnt_0_5, pcnt_1_0, pcnt_2_5, pcnt_5_0, pcnt_10_0)
    WITH openweather_hourly AS (
        SELECT
            DATE_ADD(
                '2025-01-01 00:00:00',
                INTERVAL FLOOR(
                    TIMESTAMPDIFF(
                        HOUR,
                        '2025-01-01 00:00:00',
                        ts
                    )
                ) * 1 HOUR
            ) AS ts_start,
            AVG(lat) AS lat,
            AVG(lon) AS lon,
            AVG(temp) AS temp,
            AVG(hum) AS hum,
            COALESCE(MAX(weather_main), 'Unknown') AS weather_main,
            COALESCE(MAX(weather_con), 'Unknown') AS weather_con,
            AVG(wind_spd) AS wind_spd,
            AVG(cloud) AS cloud,
            AVG(rain) AS rain
        FROM openweather
        GROUP BY ts_start
    ),
    raindropdust_hourly AS (
        SELECT
            DATE_ADD(
                '2025-01-01 00:00:00',
                INTERVAL FLOOR(
                    TIMESTAMPDIFF(
                        HOUR,
                        '2025-01-01 00:00:00',
                        ts
                    )
                ) * 1 HOUR
            ) AS ts_start,
            AVG(temp) AS temp,
            MAX(temp) AS temp_max,
            MIN(temp) AS temp_min,
            AVG(light) AS light,
            AVG(hum) AS hum,
            AVG(aqi) AS aqi,
            AVG(pm1_0) AS pm1_0,
            AVG(pm2_5) AS pm2_5,
            AVG(pm10_0) AS pm10_0,
            AVG(pm1_0_atm) AS pm1_0_atm,
            AVG(pm2_5_atm) AS pm2_5_atm,
            AVG(pm10_0_atm) AS pm10_0_atm,
            AVG(pcnt_0_3) AS pcnt_0_3,
            AVG(pcnt_0_5) AS pcnt_0_5,
            AVG(pcnt_1_0) AS pcnt_1_0,
            AVG(pcnt_2_5) AS pcnt_2_5,
            AVG(pcnt_5_0) AS pcnt_5_0,
            AVG(pcnt_10_0) AS pcnt_10_0
        FROM raindropdust
        GROUP BY ts_start
    )
    SELECT
        COALESCE(o.ts_start, r.ts_start) AS ts,
        o.lat,
        o.lon,
        r.temp AS temp,
        r.temp_max,
        r.temp_min,
        r.hum AS hum,
        o.weather_main,
        o.weather_con,
        o.wind_spd,
        o.cloud,
        o.rain,
        r.light,
        r.aqi,
        r.pm1_0,
        r.pm2_5,
        r.pm10_0,
        r.pm1_0_atm,
        r.pm2_5_atm,
        r.pm10_0_atm,
        r.pcnt_0_3,
        r.pcnt_0_5,
        r.pcnt_1_0,
        r.pcnt_2_5,
        r.pcnt_5_0,
        r.pcnt_10_0
    FROM openweather_hourly o
    INNER JOIN raindropdust_hourly r ON o.ts_start = r.ts_start
    WHERE o.ts_start > (SELECT MAX(ts) FROM hourly)
```
## Node-Red
```JSON
[
    {
        "id": "e6d051bdd4f29392",
        "type": "tab",
        "label": "Flow 8",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "a15bcc4ae7fc93e6",
        "type": "inject",
        "z": "e6d051bdd4f29392",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "0 0-22 * * *",
        "once": true,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 190,
        "y": 180,
        "wires": [
            [
                "5021077ce0f3d646",
                "a6bbec957d70e9a5"
            ]
        ]
    },
    {
        "id": "14d34bb81475e5b8",
        "type": "mysql",
        "z": "e6d051bdd4f29392",
        "mydb": "4fb8df5a9ebe966f",
        "name": "",
        "x": 860,
        "y": 180,
        "wires": [
            []
        ]
    },
    {
        "id": "5021077ce0f3d646",
        "type": "template",
        "z": "e6d051bdd4f29392",
        "name": "DELETE 1 ROW",
        "field": "topic",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "DELETE FROM hourly\nORDER BY ts DESC\nLIMIT 1;",
        "output": "str",
        "x": 430,
        "y": 180,
        "wires": [
            [
                "14d34bb81475e5b8"
            ]
        ]
    },
    {
        "id": "a6bbec957d70e9a5",
        "type": "template",
        "z": "e6d051bdd4f29392",
        "name": "HOURLY PROCESSING",
        "field": "topic",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "INSERT INTO hourly (ts, lat, lon, temp, temp_max, temp_min, hum,\n                    weather_main, weather_con, wind_spd, cloud,\n                    rain, light, aqi, pm1_0, pm2_5, pm10_0,\n                    pm1_0_atm, pm2_5_atm, pm10_0_atm, pcnt_0_3,\n                    pcnt_0_5, pcnt_1_0, pcnt_2_5, pcnt_5_0, pcnt_10_0)\n    WITH openweather_hourly AS (\n        SELECT\n            DATE_ADD(\n                '2025-01-01 00:00:00',\n                INTERVAL FLOOR(\n                    TIMESTAMPDIFF(\n                        HOUR,\n                        '2025-01-01 00:00:00',\n                        ts\n                    )\n                ) * 1 HOUR\n            ) AS ts_start,\n            AVG(lat) AS lat,\n            AVG(lon) AS lon,\n            AVG(temp) AS temp,\n            AVG(hum) AS hum,\n            COALESCE(MAX(weather_main), 'Unknown') AS weather_main,\n            COALESCE(MAX(weather_con), 'Unknown') AS weather_con,\n            AVG(wind_spd) AS wind_spd,\n            AVG(cloud) AS cloud,\n            AVG(rain) AS rain\n        FROM openweather\n        GROUP BY ts_start\n    ),\n    raindropdust_hourly AS (\n        SELECT\n            DATE_ADD(\n                '2025-01-01 00:00:00',\n                INTERVAL FLOOR(\n                    TIMESTAMPDIFF(\n                        HOUR,\n                        '2025-01-01 00:00:00',\n                        ts\n                    )\n                ) * 1 HOUR\n            ) AS ts_start,\n            AVG(temp) AS temp,\n            MAX(temp) AS temp_max,\n            MIN(temp) AS temp_min,\n            AVG(light) AS light,\n            AVG(hum) AS hum,\n            AVG(aqi) AS aqi,\n            AVG(pm1_0) AS pm1_0,\n            AVG(pm2_5) AS pm2_5,\n            AVG(pm10_0) AS pm10_0,\n            AVG(pm1_0_atm) AS pm1_0_atm,\n            AVG(pm2_5_atm) AS pm2_5_atm,\n            AVG(pm10_0_atm) AS pm10_0_atm,\n            AVG(pcnt_0_3) AS pcnt_0_3,\n            AVG(pcnt_0_5) AS pcnt_0_5,\n            AVG(pcnt_1_0) AS pcnt_1_0,\n            AVG(pcnt_2_5) AS pcnt_2_5,\n            AVG(pcnt_5_0) AS pcnt_5_0,\n            AVG(pcnt_10_0) AS pcnt_10_0\n        FROM raindropdust\n        GROUP BY ts_start\n    )\n    SELECT\n        COALESCE(o.ts_start, r.ts_start) AS ts,\n        o.lat,\n        o.lon,\n        r.temp AS temp,\n        r.temp_max,\n        r.temp_min,\n        r.hum AS hum,\n        o.weather_main,\n        o.weather_con,\n        o.wind_spd,\n        o.cloud,\n        o.rain,\n        r.light,\n        r.aqi,\n        r.pm1_0,\n        r.pm2_5,\n        r.pm10_0,\n        r.pm1_0_atm,\n        r.pm2_5_atm,\n        r.pm10_0_atm,\n        r.pcnt_0_3,\n        r.pcnt_0_5,\n        r.pcnt_1_0,\n        r.pcnt_2_5,\n        r.pcnt_5_0,\n        r.pcnt_10_0\n    FROM openweather_hourly o\n    INNER JOIN raindropdust_hourly r ON o.ts_start = r.ts_start\n    WHERE o.ts_start > (SELECT MAX(ts) FROM hourly)",
        "output": "str",
        "x": 450,
        "y": 260,
        "wires": [
            [
                "baaf42d1f918330c"
            ]
        ]
    },
    {
        "id": "baaf42d1f918330c",
        "type": "delay",
        "z": "e6d051bdd4f29392",
        "name": "",
        "pauseType": "delay",
        "timeout": "37",
        "timeoutUnits": "seconds",
        "rate": "1",
        "nbRateUnits": "1",
        "rateUnits": "second",
        "randomFirst": "1",
        "randomLast": "5",
        "randomUnits": "seconds",
        "drop": false,
        "allowrate": false,
        "outputs": 1,
        "x": 680,
        "y": 260,
        "wires": [
            [
                "14d34bb81475e5b8"
            ]
        ]
    },
    {
        "id": "4fb8df5a9ebe966f",
        "type": "MySQLdatabase",
        "name": "",
        "host": "iot.cpe.ku.ac.th",
        "port": "3306",
        "db": "b6610545324",
        "tz": "",
        "charset": "UTF8"
    }
]
```