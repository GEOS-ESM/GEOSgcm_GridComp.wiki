make_bcs script is good to create surface tiles and surface boundary condition model input files.

Enter the Atmospheric Horizontal Resolution Code(s) to build:
----------------------------------------------------------------------------------------------
     Lat/Lon                     Cubed-Sphere                  EASE (land-only)
----------------------------------------------------------------------------------------------
   b --  2  deg                c48  --  2   deg           m1  --  1km EASEv2 Grid
   c --  1  deg                c90  --  1   deg           m2  --  3km EASEv2 Grid
                                                          m9  --  9km EASEv2 Grid
                                                          m36 -- 36km EASEv2 Grid
                                                          m25 -- 25km EASEv1 Grid
   d -- 1/2 deg                c180 -- 1/2  deg (56-km)
   e -- 1/4 deg (35-km)        c360 -- 1/4  deg (28-km)
                               c720 -- 1/8  deg (14-km)
                               c1000 - 1/10 deg (10-km)
                               c1440 - 1/16 deg ( 7-km)
                               c2880 - 1/32 deg ( 3-km)
                               c3072 - 1/32 deg ( 3-km)
                               c5760 - 1/64 deg (1.5-km)

Select the choice of Land BCs version  to use:
      where:  F25  -- Fortuna-2_5
              GM4  -- /discover/nobackup/ltakacs/bcs/Ganymed-4_0/
              ICA  -- /discover/nobackup/ltakacs/bcs/Icarus/
              NL3  -- /discover/nobackup/ltakacs/bcs/Icarus-NLv3/
              NL4  -- /discover/nobackup/projects/gmao/smap/bcs_temporary/NLv4/
              NL4p -- /discover/nobackup/projects/gmao/smap/bcs_temporary/NLv4p/
              parameter configuration and ancillary data.
               NOTE: Due to compiler differences, code improvements and bug fixes that have taken place since above
                     archived BCs were created, current source codes cannot reproduce identical BCs to them.
                     Nevertheless the impact of those differences on science is insignificant and science should match.

              (OR If you want to use the latest under development version of land BCs, press ENTER.)

Enter the Ocean Resolution Code(s) to build:
      where:  O1 --   Low-Resolution Reynolds 1   deg (Lon/Lat Data-Ocean:  360x180 )
              O2 --   Med-Resolution Reynolds 1/4 deg (Lon/Lat Data-Ocean: 1440x720 )
              O3 --  High-Resolution    OSTIA 1/8 deg (Lon/Lat Data-Ocean: 2880x1440)
              T1 --   Low-Resolution Tripolar 3   deg (MOM-Tripolar-Ocean:  120x65  )
              T2 --   Med-Resolution Tripolar 1   deg (MOM-Tripolar-Ocean:  360x200 )
              T3 --  High-Resolution Tripolar 1/2 deg (MOM-Tripolar-Ocean:  720x410 )
              T4 --  High-Resolution Tripolar 1/4 deg (MOM-Tripolar-Ocean: 1440x1080)
              CS --  Cubed-Sphere Ocean               (Cubed-Sphere Data-Ocean      )
              (Select anything just to move forward for land-only EASE grids.)


Atmospheric Codes: c90
 Ocean Resolution: T1
 Land BCs version: NL3

Select the MOM Grid version to use:
      where:  m5 --   MOM5 Grid
              m6 --   MOM6 Grid

select group: [g0624]
