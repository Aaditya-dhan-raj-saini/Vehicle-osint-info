import os
import time
from rich.console import Console
from rich.panel import Panel
from rich.table import Table

console = Console()

def banner():
    os.system('clear')
    # Aapka requested banner name "Vehicle Hack" aur creator "Aaditya"
    banner_text = """
[bold cyan]
__     __   _     _      _        _    _            _    
\ \   / /__| |__ (_) ___| | ___  | |  | | __ _  ___| | __
 \ \ / / _ \ '_ \| |/ __| |/ _ \ | |__| |/ _` |/ __| |/ /
  \ V /  __/ | | | | (__| |  __/ |  __  | (_| | (__|   < 
   \_/ \___|_| |_|_|\___|_|\___| |_|  |_|\__,_|\___|_|\_\
[/bold cyan]
[bold green]             CREATOR: AADITYA | VERSION: 1.0[/bold green]
[bold red]        NOTE: FOR EDUCATIONAL PURPOSES ONLY[/bold red]
    """
    console.print(Panel(banner_text, title="[bold yellow]Vehicle Info OSINT[/bold yellow]", subtitle="[bold blue]Developed by Aaditya[/bold blue]"))

def get_vehicle_info(plate_number):
    # Note: Real life mein yahan API call aayegi (e.g., Rapido API ya RTO API)
    # Yeh ek dummy representation hai GUI dikhane ke liye
    console.print(f"\n[bold yellow][*] Searching details for: {plate_number}...[/bold yellow]")
    time.sleep(2)
    
    data = {
        "Owner Name": "John Doe (Example)",
        "Registration Date": "12-May-2022",
        "Chassis No": "MD622GVXXXXXX",
        "Engine No": "GE45XXXXX",
        "Vehicle Model": "Royal Enfield Classic 350",
        "Fuel Type": "Petrol",
        "Fitness Upto": "10-May-2037",
        "Insurance": "Active"
    }
    return data

def display_info(data):
    table = Table(title="Vehicle Details Found", show_header=True, header_style="bold magenta")
    table.add_column("Field", style="dim", width=20)
    table.add_column("Information", style="bold green")

    for key, value in data.items():
        table.add_row(key, value)

    console.print(table)

def main():
    banner()
    plate = console.input("[bold white]Enter Vehicle Number (e.g., DL3SAY1234): [/bold white]")
    
    if plate:
        info = get_vehicle_info(plate)
        display_info(info)
    else:
        console.print("[bold red]Invalid Input![/bold red]")

if __name__ == "__main__":
    main()
