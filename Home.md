using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SumaLiczbDodatnich
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Witaj w programie obliczajacym sume liczb dodatnich oraz srednia arytmetyczna.");
            while (true)
            {
                int liczba, sd, ld, i, liczbydodawane, srd;      /*liczba - odpowiada za ile liczb ma zostac wprowadzonych z klawiatury, sd - suma liczb dodatnich, ld - ilosc liczb dodatnich, srd - srednia ary. */
                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine("Wprowadz ile chcesz dodac liczb");
                string n = Console.ReadLine();
                liczba = int.Parse(n);
                if (liczba > 0) ;
                else
                {
                    while (liczba < 1)
                    {
                        Console.ForegroundColor = ConsoleColor.Red;
                        Console.WriteLine("Blad liczba, ilosci wprowadzany liczb musi byc wiekasz od 0!");
                        Console.ForegroundColor = ConsoleColor.White;
                        n = Console.ReadLine();
                        liczba = int.Parse(n);
                    }
                }
                sd = 0;
                ld = 0;
                srd = 0;
                for (i = 0; i < liczba; i++)
                {
                    Console.WriteLine("Wprowadz liczbe: ");
                    string x = Console.ReadLine();
                    liczbydodawane = int.Parse(x);
                    if (liczbydodawane > 0)
                    {
                        ld++;
                        sd = sd + liczbydodawane;
                    }
                    else;
                }
                if (ld > 0)
                {
                    srd = sd / ld;
                }
                else
                {
                    Console.WriteLine("Nie podano liczb wiekszych od 0.");
                }
                Console.ForegroundColor =  ConsoleColor.Yellow;
                Console.WriteLine("Suma: " + sd);
                Console.WriteLine("Srednia arytmetyczna: " + srd);

                Console.ForegroundColor = ConsoleColor.Green;
                Console.WriteLine("Wprowadz 1 aby zaczac od nowa lub inna liczbe aby zakonczyc.");
                string replay = Console.ReadLine();
                int tak = int.Parse(replay);
                if (tak == 1) ;
                else
                {
                    return;
                }
            }
        }
    }
}
