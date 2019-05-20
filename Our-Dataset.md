Before moving on to how we can apply INLA in different frameworks, let's introduce our dataset first!

Our dataset consists of:
- Climate data in Hong Kong ([Source: HKO](https://www.hko.gov.hk/contente.htm))
- Ovitrap index data in Hong Kong ([Source: FEHD](https://www.fehd.gov.hk/english/pestcontrol/dengue_fever/images/monthlyOvitrap_2009-2018.pdf))

We divided the whole Hong Kong region into 4 different areas:
- Hong Kong Island
- Kowloon
- North Territories (South)
- North Territories (North)

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/map.PNG">
</p>

The dataset csv files can be found under the folder [dat](https://github.com/katsudon16/inla-tutorial/tree/master/dat); they consist of the monthly climate and ovitrap data for each area:
- [monthly_data_NTS.csv](https://github.com/katsudon16/inla-tutorial/blob/master/dat/monthly_data_NTS.csv)
- [monthly_data_NTN.csv](https://github.com/katsudon16/inla-tutorial/blob/master/dat/monthly_data_NTN.csv)
- [monthly_data_KL.csv](https://github.com/katsudon16/inla-tutorial/blob/master/dat/monthly_data_KL.csv)
- [monthly_data_HK.csv](https://github.com/katsudon16/inla-tutorial/blob/master/dat/monthly_data_HK.csv)

Each file contains data from the year 2009 to 2018. The description of each field can be found below:
- `year`
: the year when the observation was taken

- `month`
: the month when the observation was taken

- `temperature_max_abs`
: the absolute daily maximum temperature (deg. C)

- `temperature_max_avg`
: the mean daily maximum temperature (deg. C)

- `temperature_avg`
: the mean temperature (deg. C)

- `temperature_min_avg`
: the mean daily minimum temperature (deg. C)

- `temperature_min_abs`
: the absolute daily minimum temperature (deg. C)

- `rel_humidity`
: the mean relative humidity (%)

- `total_rain`
: the total rainfall (mm)

- `wind_dir`
: the prevailing wind direction (degrees)

- `wind_speed`
: the mean wind speed (km/h)

- `ovitrap_idx`
: the ovitrap index