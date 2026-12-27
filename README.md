# rocket_flight_simulator.py 1D rocket flight simulator in Python: thrust, drag, mass loss, thin air, coasting and descent, with graphs.

# ROCKET FLIGHT SIMULATOR
# Sessions 1-12 combined, all values entered by the user.
# Features: pre-launch checks, dry mass + fuel mass (mass loss), air drag,
# air that thins with height, coasting, apogee, descent and impact speed.

import math
import matplotlib.pyplot as plt

# ---------------------------------------------------------------
# CONSTANTS (Session 1)
# ---------------------------------------------------------------
g = 9.8                # gravity, m/s^2
AIR_DENSITY = 1.225    # kg/m^3 at sea level
DRAG_COEFF = 0.5       # how streamlined the shape is
DEFAULT_AREA = 0.05    # front area, m^2
DT = 0.1               # time step, seconds (Session 10: smaller = more accurate)
SCALE_HEIGHT = 8500    # metres: air density falls to 37% every 8500 m (Session 12)
USE_THIN_AIR = True    # False = fixed sea-level density


# ---------------------------------------------------------------
# PHYSICS FUNCTIONS (Sessions 1, 6, 9)
# ---------------------------------------------------------------
def weight_of(mass):
    return mass * g


def thrust_to_weight(thrust, mass):
    return thrust / weight_of(mass)


def kinetic_energy(mass, speed):
    return 0.5 * mass * speed ** 2


def air_density(altitude):
    if USE_THIN_AIR:
        return AIR_DENSITY * math.exp(-altitude / SCALE_HEIGHT)
    return AIR_DENSITY


def drag_force(velocity, area, altitude=0):
    return 0.5 * air_density(altitude) * DRAG_COEFF * area * velocity ** 2


def ideal_delta_v(thrust, burn_time, start_mass, end_mass):
    burn_rate = (start_mass - end_mass) / burn_time
    exhaust_velocity = thrust / burn_rate
    return exhaust_velocity * math.log(start_mass / end_mass)    # Session 9


# ---------------------------------------------------------------
# SAFE INPUT (Session 2, plus try/except)
# ---------------------------------------------------------------
def ask_number(prompt, minimum=None, maximum=None, whole=False, default=None):
    while True:
        text = input(prompt).strip()
        if text == "" and default is not None:
            return default
        try:
            value = float(text)
        except ValueError:
            print("  Please type a number, for example 12 or 9.8")
            continue
        if minimum is not None and value < minimum:
            print(f"  Value must be at least {minimum}")
            continue
        if maximum is not None and value > maximum:
            print(f"  Value must be at most {maximum}")
            continue
        if whole:
            value = int(value)
        return value


def ask_weather():
    while True:
        text = input("Weather (clear / rainy / stormy): ").strip().lower()
        if text in ["clear", "rainy", "stormy"]:
            return text
        print("  Please type clear, rainy or stormy")


# ---------------------------------------------------------------
# PRE-LAUNCH CHECK (Sessions 3 and 5)
# ---------------------------------------------------------------
def prelaunch_check(fuel, weather, wind, twr):
    problems = []
    if fuel <= 70:
        problems.append("fuel is 70% or below")
    if weather != "clear":
        problems.append(f"weather is {weather}")
    if wind >= 30:
        problems.append("wind is 30 km/h or more")
    if twr < 1:
        problems.append("thrust-to-weight is below 1, so it cannot lift off")

    if len(problems) > 0:
        return "NO GO", problems
    elif twr < 1.2:
        return "WARNING", ["thrust-to-weight margin is very low"]
    else:
        return "GO", []


# ---------------------------------------------------------------
# LIST HELPERS (Session 5)
# ---------------------------------------------------------------
def find_biggest_index(numbers):
    best_index = 0
    for i in range(len(numbers)):
        if numbers[i] > numbers[best_index]:
            best_index = i
    return best_index


# ---------------------------------------------------------------
# THE FULL FLIGHT ENGINE (Sessions 4, 5, 6, 9, 10)
# burn -> coast -> apogee -> fall -> impact
# ---------------------------------------------------------------
def simulate_full_flight(dry_mass, fuel_mass, thrust, burn_time, area,
                         use_drag=True, dt=DT):
    burn_rate = fuel_mass / burn_time
    mass = dry_mass + fuel_mass
    velocity = 0
    altitude = 0
    step = 0
    times = [0]
    velocities = [0]
    altitudes = [0]

    while True:
        step = step + 1
        t = step * dt
        burning = t <= burn_time + 0.000001
        engine = thrust if burning else 0

        drag = drag_force(velocity, area, altitude) if use_drag else 0
        if velocity < 0:
            drag = -drag                       # drag opposes motion
        acceleration = (engine - mass * g - drag) / mass
        velocity = velocity + acceleration * dt
        altitude = altitude + velocity * dt
        if burning:
            mass = mass - burn_rate * dt

        if altitude <= 0:
            altitude = 0
            times.append(t)
            velocities.append(velocity)
            altitudes.append(altitude)
            break

        times.append(t)
        velocities.append(velocity)
        altitudes.append(altitude)

        if t > 20000:                          # safety stop
            break

    return times, velocities, altitudes


def analyse_flight(times, velocities, altitudes, burn_time, dt=DT):
    burn_i = round(burn_time / dt)
    apogee_i = find_biggest_index(altitudes)
    return {
        "burnout_speed": velocities[burn_i],
        "burnout_altitude": altitudes[burn_i],
        "apogee": altitudes[apogee_i],
        "apogee_time": times[apogee_i],
        "flight_time": times[-1],
        "impact_speed": abs(velocities[-1]),
        "landed": altitudes[-1] == 0,
    }


# ---------------------------------------------------------------
# OUTPUT (Sessions 2, 4, 7)
# ---------------------------------------------------------------
def print_spec_sheet(name, r):
    print("=" * 36)
    print(f"ROCKET SPEC SHEET: {name}")
    print("=" * 36)
    print(f"Dry mass:         {r['dry_mass']} kg")
    print(f"Fuel mass:        {r['fuel_mass']} kg")
    print(f"Liftoff mass:     {r['liftoff_mass']} kg")
    print(f"Thrust:           {r['thrust']} N")
    print(f"Burn time:        {r['burn_time']} s")
    print(f"Front area:       {r['area']} m^2")
    print(f"Liftoff weight:   {weight_of(r['liftoff_mass']):.1f} N")
    print(f"Thrust-to-weight: {r['twr']:.3f}")


def countdown(start=5):
    for i in range(start, 0, -1):
        print(i)
    print("Liftoff!")


def plot_results(results, use_drag):
    plt.figure(figsize=(11, 4))
    for name in results:
        plt.subplot(1, 2, 1)
        plt.plot(results[name]["times"], results[name]["altitudes"], label=name)
        plt.subplot(1, 2, 2)
        plt.plot(results[name]["times"], results[name]["velocities"], label=name)

    drag_text = "with drag" if use_drag else "no drag"

    plt.subplot(1, 2, 1)
    plt.title(f"Altitude vs Time ({drag_text})")
    plt.xlabel("Time (s)")
    plt.ylabel("Altitude (m)")
    plt.legend()
    plt.grid(True)

    plt.subplot(1, 2, 2)
    plt.title(f"Velocity vs Time ({drag_text})")
    plt.xlabel("Time (s)")
    plt.ylabel("Velocity (m/s)  [negative = falling]")
    plt.legend()
    plt.grid(True)

    plt.tight_layout()
    plt.savefig("rocket_comparison_v2.png", dpi=150)
    plt.show()


# ---------------------------------------------------------------
# MAIN PROGRAM
# ---------------------------------------------------------------
def run_once():
    print()
    print("#" * 40)
    print("   ROCKET FLIGHT SIMULATOR")
    print("#" * 40)

    print("\nSTEP 1: Launch-day conditions")
    fuel = ask_number("Fuel percent (0-100): ", 0, 100)
    weather = ask_weather()
    wind = ask_number("Wind speed in km/h: ", 0)

    print("\nSTEP 2: Design your rockets")
    count = ask_number("How many rockets to compare (1-3): ", 1, 3, whole=True)

    rockets = {}
    for i in range(1, count + 1):
        print(f"\n--- Rocket {i} ---")
        name = input("Name: ").strip()
        if name == "" or name in rockets:
            name = f"Rocket{i}"
            print(f"  Using the name {name}")
        dry_mass = ask_number("Dry mass in kg, no fuel (try 200): ", 0.1)
        fuel_mass = ask_number("Fuel mass in kg (try 300): ", 0.1)
        thrust = ask_number("Thrust in newtons (try 12000): ", 1)
        burn_time = ask_number("Burn time in seconds (try 20): ", 1, 600, whole=True)
        area = ask_number(f"Front area in m^2 (Enter for {DEFAULT_AREA}): ",
                          0.001, default=DEFAULT_AREA)
        liftoff_mass = dry_mass + fuel_mass
        rockets[name] = {
            "dry_mass": dry_mass,
            "fuel_mass": fuel_mass,
            "liftoff_mass": liftoff_mass,
            "thrust": thrust,
            "burn_time": burn_time,
            "area": area,
            "twr": thrust_to_weight(thrust, liftoff_mass),
        }

    use_drag_text = input("\nInclude air drag? (y/n, Enter for yes): ").strip().lower()
    use_drag = use_drag_text != "n"

    print("\nSTEP 3: Pre-launch checklist")
    results = {}
    for name in rockets:
        r = rockets[name]
        print()
        print_spec_sheet(name, r)
        status, problems = prelaunch_check(fuel, weather, wind, r["twr"])
        print(f"STATUS: {status}")
        for p in problems:
            print(f"  - {p}")
        if status != "NO GO":
            results[name] = {"status": status}

    if len(results) == 0:
        print("\nNo rocket is cleared to launch. Change the conditions or the")
        print("designs and try again.")
        return

    print("\nSTEP 4: Launch")
    countdown()

    for name in results:
        r = rockets[name]
        t, v, a = simulate_full_flight(r["dry_mass"], r["fuel_mass"], r["thrust"],
                                       r["burn_time"], r["area"], use_drag)
        info = analyse_flight(t, v, a, r["burn_time"])
        info["ideal_dv"] = ideal_delta_v(r["thrust"], r["burn_time"],
                                         r["liftoff_mass"], r["dry_mass"])
        info["times"] = t
        info["velocities"] = v
        info["altitudes"] = a
        info["status"] = results[name]["status"]
        results[name] = info

    print("\nSTEP 5: Results")
    print(f"{'Rocket':10s}{'Burnout m/s':>12s}{'Ideal dv':>10s}{'Apogee m':>11s}"
          f"{'Apogee s':>10s}{'Flight s':>10s}{'Impact m/s':>12s}")
    for name in results:
        x = results[name]
        print(f"{name:10s}{x['burnout_speed']:12.1f}{x['ideal_dv']:10.1f}"
              f"{x['apogee']:11.1f}{x['apogee_time']:10.1f}"
              f"{x['flight_time']:10.1f}{x['impact_speed']:12.1f}")

    for name in results:
        if not results[name]["landed"]:
            print(f"Note: {name} had not landed when the safety limit was reached.")

    best_name = None
    best_apogee = -1
    for name in results:
        if results[name]["apogee"] > best_apogee:
            best_apogee = results[name]["apogee"]
            best_name = name
    print(f"\nHighest apogee: {best_name} ({best_apogee:.1f} m)")
    print("Ideal dv = rocket-equation speed gain with no gravity or drag.")

    plot_results(results, use_drag)


while True:
    run_once()
    again = input("\nRun another simulation? (y/n): ").strip().lower()
    if again != "y":
        print("Thank you for flying.")
        break
