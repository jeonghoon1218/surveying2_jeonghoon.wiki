1.6.5.2 데이터 로드
![스크린샷(499)](https://user-images.githubusercontent.com/112859307/190953079-d86bdca7-e595-4409-bab6-0317af3d32a6.png)
  library(sf)
  
  shape <- st_read("C:/GIS/WK1/statistical_gis_boundaries_london/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")
  
![스크린샷(500)](https://user-images.githubusercontent.com/112859307/190953113-0311af4d-e3f8-4c6f-b532-b5a2b98f9067.png)
  shape <- st_read("London_Borough_Excluding_MHW.shp")

![스크린샷(501)](https://user-images.githubusercontent.com/112859307/190953119-600fe7e7-a0af-4773-90ee-07aa1c1242ec.png)
  summary(shape)

  plot(shape)
  
![스크린샷(502)](https://user-images.githubusercontent.com/112859307/190953144-842aeac7-bfe0-40ac-a3d6-aad166944e28.png)
  library(sf)
  shape %>% 
    st_geometry() %>%
    plot()
  
![스크린샷(503)](https://user-images.githubusercontent.com/112859307/190953182-5777c3e4-b8da-4159-baf9-7169f46e1e46.png)
  library(tidyverse)
  mycsv <-  read_csv("C:/GIS/WK1/statistical_gis_boundaries_london/statistical-gis-boundaries-london/fly-tipping-borough--.csv",skip=1)

![스크린샷(504)](https://user-images.githubusercontent.com/112859307/190953193-6b6531d5-5651-4abe-9092-b0370ee2ff9a.png)
  mycsv 

1.6.5.3 데이터 조인
  
![스크린샷(505)](https://user-images.githubusercontent.com/112859307/190953246-d2eee801-d420-4048-98b1-578fc816dc95.png)
shape <- shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE", 
        by.y="? ???")
![스크린샷(506)](https://user-images.githubusercontent.com/112859307/190953257-f4b85580-dc3c-4b5c-b23c-545bad98fb03.png)
shape%>%
  head(., n=10)

![스크린샷(507)](https://user-images.githubusercontent.com/112859307/190953270-eee44e10-57eb-479b-b994-cbe9e96eb35a.png)
library(tmap)
tmap_mode("plot")
shape %>%
  qtm(.,fill = "2011-12")
완성 !
