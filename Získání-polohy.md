# Získání polohy zařízení 🌎 
Pro získání polohy zařízení budeme potřebovat tuto funkci povolit v nastavení projektu.
![Nastavení v appxmanifest](http://csharpcorner.mindcrackerinc.netdna-cdn.com/article/get-device-current-location-in-windows-10-uwp/Images/image001.png)

Dale je potřeba zahrnout jmenný prostor [Windows.Devices.Geolocation](https://docs.microsoft.com/en-us/uwp/api/windows.devices.geolocation)

    using Windows.Devices.Geolocation;

Vycházíme z [dokumentace](https://docs.microsoft.com/en-us/windows/uwp/maps-and-location/get-location), jen trochu jednodušeji (možná to může někdy spadnout :trollface: )

Vytvoříme třídu, která se pokusí o získání aktuální polohy zařízení a po pokusu vyvolá událost. Tato událost bude mít argument s výsledkem pokusu (tzn. jestli to vyšlo a v tom případě i třídu [Geoposition ](https://docs.microsoft.com/en-us/uwp/api/windows.devices.geolocation.geoposition#Windows_Devices_Geolocation_Geoposition_Coordinate). Z ní později budeme schopni získat souřadnice pomocí:

    var lat = Geoposition.Coordinate.Point.Position.Latitude;
    var lon = Geoposition.Coordinate.Point.Position.Longitude;

## PositionEventArg
Tato třída ponese informace o výsledku lokalizace. do Msq si můžeme uložit například informaci z jakého důvodu lokalizace neuspěla. Většinou to bude asi z nedostatečných práv.

    class PositionEventArg
    {
        public string Msg { get; private set; }
        public Geoposition Pos { get; private set; }
        public bool Status { get; private set; }

        public PositionEventArg(Geoposition pos = null, string msg = null)
        {
            this.Msg = msg;
            this.Pos = pos
            this.Status = pos == null ? false : true;
        }        
    }
## GeoLocation
Tato statická třída bude obstarávat získání polohy zařízení.
Nejdříve zjistíme, jestli máme práva (aplikace si o ně požádá při spuštění). Pokud ne, vyhodíme argument bez pozice, pokud ano, zavoláme metodu [GetGeopositionAsync()](https://docs.microsoft.com/en-us/uwp/api/windows.devices.geolocation.geolocator#Windows_Devices_Geolocation_Geolocator_GetGeopositionAsync) třídy [Geolocator ](https://docs.microsoft.com/en-us/uwp/api/windows.devices.geolocation.geolocator). Ještě nastavíme `DesiredAccuracyInMeters = 0` abychom nečekali na zpřesnění polohy, které nám stejně ničemu nepomůže.


    static class GeoLocation
    {
        public delegate void DelegateOnLocate(PositionEventArg e);
        public static event DelegateOnLocate OnLocate;        
        public static async void GetLocation()
        {
            // pozadam o pristup k poloze
            var accesStatus = await Geolocator.RequestAccessAsync();

            if (accesStatus != GeolocationAccessStatus.Allowed )
            {
                // Nemam pristup
                OnLocate(new PositionEventArg( null, "Nemam prava"));
            }
            else
            {
                // DesiredAccuracyInMeters = 0 ... vrati co muze. Neceka na presny vysledek
                var geolocator = new Geolocator { DesiredAccuracyInMeters = 0 };
                var position = await geolocator.GetGeopositionAsync();
                OnLocate(new PositionEventArg(position));
            }
        }       
    }
