# Farmer-Information-System
Farmer Information System

print("====================================")
print("       FARMER INFORMATION SYSTEM")
print("====================================")

name = input("Enter Farmer Name: ")
village = input("Enter Village Name: ")
land = float(input("Enter Land in Acres: "))
crop = input("Enter Crop Name: ")

print("\n----- FARMER DETAILS -----")
print("Farmer Name:", name)
print("Village Name:", village)
print("Land:", land, "Acres")
print("Crop Name:", crop)

print("\n----- FARMING ACTIVITIES -----")

activities = [
    "Preparing the Land",
    "Sowing Seeds",
    "Watering Crops",
    "Using Fertilizers",
    "Removing Weeds",
    "Harvesting Crops"
]

for activity in activities:
    print("-", activity)

print("\n----- FARMER BENEFITS -----")

benefits = [
    "Food Production",
    "Income Generation",
    "Employment",
    "Supporting the Economy"
]

for benefit in benefits:
    print("-", benefit)

print("\nFARMER IS THE BACKBONE OF OUR COUNTRY!")
print("JAI KISAN! 🌾")
