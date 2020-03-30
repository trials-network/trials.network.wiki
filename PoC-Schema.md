# Observations
(Group, ShortName, Name, NumberFormat,  NormalRange, RedRange, MaxRange, Unit)
TODO: normal-range/max-range should be per age group/cohort 

[
("Temperature", Temp", "Temperature", "D1", (35.5, 37), (35, 39), (0, 45), "celsius"),

("Heartbeat", "BPM", "Heartbeats per Minute", "Int", (40, 140), (30, 180), (0, 300), "count per minute"),

("Blood Pressure", "BPMin", "Blood Pressure Min", "Int", (60, 90), (50, 110), (0, 300), "mm Hg"),
("Blood Pressure", "BPMax", "Blood Pressure Max", "Int", (100, 140), (80, 160), (0, 300), "mm Hg" )

("Blood Gases", "O2", "Oxygen Saturation", "D1", (90, 100), (80, 100), (0, 100), "%"),
("Blood Gases", "pH", "Arterial Blood pH", "D2", (7.38, 7.42), (7.3, 7.5), (6, 9), "pH"),
("Blood Gases", "BiC", "Bicarbonate", "D0", (22, 28), (18, 32), (0, 100), "milliequivalents per liter"),
("Blood Gases", "PPO2", "Partial Pressure of Oxygen", "D1", (75, 100), (60, 100), (0, 100), "mm Hg"),
("Blood Gases", "PPCO2", "Partial Pressure of Carbon Dioxide", "D1", (38, 42), (36, 44), (0, 100), "mm Hg"),

("Complete Blood Count", "RBC", "Red Blood Cells", "D2", (4, 5.4), (3, 7), (0, 10), "M/muL"),
("Complete Blood Count", "WBC", "White Blood Count", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL"),
("Complete Blood Count", "Basophiles", "WBC/Basophils", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL"),
("Complete Blood Count", "Eosinophils", "WBC/Eosinophils", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL"),
("Complete Blood Count", "Lymphocytes", "WBC/Lymphocytes", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL"),
("Complete Blood Count", "Monocytes", "WBC/Monocytes", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL")
("Complete Blood Count", "Neutrophils", "WBC/Neutr,ophils", "D2", (4.5, 11.5), (3, 15), (0, 100), "K/muL"),
("Complete Blood Count", "Hb", "Hemoglobin", "D1", (12, 15), (10, 17), (0, 100), "g/dL"),
("Complete Blood Count", "Hct", "Hematocrit", "D1", (35, 49), (30, 60), (0, 100), "%"),
("Complete Blood Count", "MCV", "Mean Cell Volume", "D1", (80, 94), (70, 100), (0, 200), "fL"),
("Complete Blood Count", "MCH", "Mean Cell Hemoglobin", "D1", (32, 36), (30, 38), (0, 100), "pg"),
("Complete Blood Count", "PLT", "Platelets", "D0", (150, 500), (50, 600), (0, 1000), "K/muL"),
("Complete Blood Count", "RA", "Reticulocyte Absolute", "D1", (0.5, 2), (0.2, 4), (0, 100), "%"),
("Complete Blood Count", "RDW", "Red Cell Distribution Width", "D1", (11.5, 14.5), (9, 18), (0, 100), "%"),
("Complete Blood Count", "MPV", "Mean Platelet Volume", "D1", (8.6, 15.5), (6, 18), (0, 100), "fL"),
("Complete Blood Count", "PDW", "Platelet Distribution Width", "D1", (8.3, 25), (4, 30), (0, 100), "fL"),
("Complete Blood Count", "IPF", "Immature Platlet Fraction", "D2", (0.3, 8.7), (0.1, 12), (0, 100), "%"),
("Complete Blood Count", "HIPF", "High Immature Platlet Fraction", "D2", (0.1, 2.7), (0.05, 4), (0, 100), "%"),
("Complete Blood Count", "PCT", "Plateletcrit", "D2", (0.15, 0.62), (0.1, 1), (0, 100), "%"),

("Plasma Levels", "DD", "D-Dimer", "D0", (208, 318), (100, 450), (0, 1000), "ng/ml"),
("Plasma Levels", "LDH", "Lactate Dehydrogenase", "D0", (140, 280), (100, 400), (0, 1000), "U/L"),
("Plasma Levels", "Fibrinogen", "Fibrinogen", "D0", (200, 400), (100, 500), (0, 1000), "mg/dL"),
]
