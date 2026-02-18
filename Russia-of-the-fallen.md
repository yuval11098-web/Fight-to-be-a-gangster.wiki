Welcome to the Fight-to-be-a-gangster wiki!
/scripts
   game_manager.gd
   city_manager.gd
   day_night.gd
   player.gd
   npc.gd
   civilian_driver.gd
   cop.gd
   gang_member.gd
   boss.gd
   vehicle.gd
   luxury_vehicle.gd
   weapon.gd
   shop.gd
   loot.gd
   mission_manager.gd
   mission_data.gd
   mission_trigger.gd
   mission_objective.gdextends Node
class_name GameManager

var money = 0
var crime_level = 0
var time_of_day = 12

var current_city = "City1"

# Cars player owns
var owned_cars = []

# FRIENDSHIP + CHARACTERS
var friendship = {
    "char1": 0,
    "char2": 0,
    "char3": 0,
    "char4": 0,
    "char5": 0
}

var unlock_req = {
    "char1": 0,
    "char2": 20,
    "char3": 40,
    "char4": 60,
    "char5": 80
}

var unlocked = {
    "char1": true,
    "char2": false,
    "char3": false,
    "char4": false,
    "char5": false
}

func add_friendship(char, amount):
    friendship[char] += amount
    if friendship[char] >= unlock_req[char]:
        unlocked[char] = true
        print(char, " unlocked!")

func add_car(car_name):
    owned_cars.append(car_name)
    print("Car added:", car_name)

func save_game():
    var data = {
        "money": money,
        "crime_level": crime_level,
        "time": time_of_day,
        "city": current_city,
        "owned_cars": owned_cars,
        "friendship": friendship,
        "unlocked": unlocked
    }
    FileAccess.open("user://save.json", FileAccess.WRITE).store_string(JSON.stringify(data))

func load_game():
    if !FileAccess.file_exists("user://save.json"):
        return
    var data = JSON.parse_string(FileAccess.open("user://save.json", FileAccess.READ).get_as_text()).result

    money = data["money"]
    crime_level = data["crime_level"]
    time_of_day = data["time"]
    current_city = data["city"]
    owned_cars = data["owned_cars"]
    friendship = data["friendship"]
    unlocked = data["unlocked"]extends Node
class_name CityManager

var cities = {
    "City1": "res://scenes/City1.tscn",
    "City2": "res://scenes/City2.tscn",
    "City3": "res://scenes/City3.tscn"
}

func load_city(name):
    if cities.has(name):
        GameManager.current_city = name
        get_tree().change_scene_to_file(cities[name])extends Node

func _process(delta):
    GameManager.time_of_day = (GameManager.time_of_day + delta * 0.08) % 24extends CharacterBody3D

@export var speed = 6
@export var health = 100

func _physics_process(delta):
    var dir = Vector3.ZERO
    dir.x = Input.get_axis("ui_left","ui_right")
    dir.z = Input.get_axis("ui_up","ui_down")
    velocity = dir * speed
    move_and_slide()

func steal_car(car):
    GameManager.add_car(car.car_name)

func take_damage(amount):
    health -= amount
    if health <= 0:
        print("Player died")extends CharacterBody3D

func _physics_process(delta):
    velocity = Vector3(randf_range(-1,1), 0, randf_range(-1,1))
    move_and_slide()extends VehicleBody3D

@export var is_luxury = false
@export var car_name = "Civilian Car"

func _physics_process(delta):
    engine_force = randf_range(-5,5)
    steering = randf_range(-0.2,0.2)extends CharacterBody3D

@export var chase_speed = 4
var player

func _ready():
    player = get_tree().get_root().get_node("World/Player")

func _physics_process(delta):
    if GameManager.crime_level > 0:
        var dir = (player.global_position - global_position).normalized()
        velocity = dir * chase_speed
        move_and_slide()extends CharacterBody3D

@export var speed = 3
@export var damage = 12
var player

func _ready():
    player = get_node("/root/World/Player")

func _physics_process(delta):
    var dir = (player.global_position - global_position).normalized()
    velocity = dir * speed
    move_and_slide()

func attack_player():
    player.take_damage(damage)extends CharacterBody3D

@export var health = 300
@export var loot_money = 500
@export var luxury_car = "Boss Supercar"

func take_damage(amount):
    health -= amount
    if health <= 0:
        die()

func die():
    print("Boss Killed!")
    GameManager.money += loot_money
    GameManager.add_car(luxury_car)extends VehicleBody3D

@export var accel = 20
@export var turn_speed = 1.5

func _physics_process(delta):
    engine_force = Input.get_axis("ui_up","ui_down") * accel
    steering = Input.get_axis("ui_left","ui_right") * turn_speedextends VehicleBody3D

@export var car_name = "Luxury Car"
@export var accel = 30
@export var turn_speed = 2.0

func _physics_process(delta):
    engine_force = Input.get_axis("ui_up","ui_down") * accel
    steering = Input.get_axis("ui_left","ui_right") * turn_speedextends Node3D

@export var damage = 20

func shoot(target):
    if target.has_method("take_damage"):
        target.take_damage(damage)extends Area3D

@export var amount = 100

func _on_body_entered(body):
    if body.name == "Player":
        GameManager.money += amount
        queue_free()
![Screenshot_20260218-183018_Google](https://github.com/user-attachments/assets/4e722969-15e7-455c-8c0c-5a31a9ca71b6)
![Screenshot_20260218-182941_Google](https://github.com/user-attachments/assets/12934eb2-8906-46b5-8ce3-0d47c4279010)
