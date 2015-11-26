#### generateRhythmicGrid()

Configuration sample:
 - Max canvas width: 1280 px
 - Ratio: 3x2
 - Baseline: 12 px
 - Columns: 12
 - Gutter: 12 px

Then, `RhythmicGridGenerator.generateRhythmicGrid(1280, '3x2', 12, 12, 12*1)` returns following data:

    
    {
        "maxCanvasWidth": 1280,
        "ratio": {
            "W": 3,
            "H": 2,
            "R": 1.5,
            "str": "3x2"
        },
        "baseline": 12,
        "columnsNum": 12,
        "gutter": {
            "W": 12,
            "H": 12
        },
        "rhythmicGrid": {
            "uBlock": {
                "W": 90,
                "H": 60
            },
            "W": 1212,
            "H": 336,
            "margin": 34,
            "canvas": {
                "H": 336,
                "W": 1280
            },
            "blocks": [
                [
                    90,
                    60,
                    1
                ],
                [
                    396,
                    264,
                    4
                ]
            ]
        }
    }
    
    

Therefore, for current grid configuration only two rhythmic blocks are generated: 90x60 and 396x264. Actual grid width is 1212px with margins of 34px on both sides (1212 + 2*34 == 1280).

Final rhythmic grid should look like this ([image url](../wiki/img/Width1280_Ratio3x2_Base12_Cols12_Gut12_Block90x60.png)):

![Width1280_Ratio3x2_Base12_Cols12_Gut12_Block90x60.png](./img/Width1280_Ratio3x2_Base12_Cols12_Gut12_Block90x60.png)

