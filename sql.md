SELECT *
  FROM [DB_9B8C9C_jarrus].[dbo].[GA_Results] where bestscore <= 579289.000000 and [Session] = '0001'

  --341 total

  --parent selection
  and parentselectiontype = 'StochasticUniversalSamplingSelection`1' --= 181
  --and parentselectiontype = 'RouletteWheelSelection`1' = 160

  --mutation types
  --and mutationtype = 'InsertMutation' = 80
  and mutationtype = 'InversionMutation' --= 234
  --and mutationtype = 'SwapMutation' = 23
  --and mutationtype = 'ScrambleMutation' = 4

  --crossover types
  --and crossovertype = 'PartialMappedCrossover' = 59
  and crossovertype = 'OrderCrossover' --= 256
  --and crossovertype = 'CycleCrossover' = 22
  --and crossovertype = 'AlternatingPositionCrossover' = 4

  order by bestscore, bestscoregeneration

  --SESSION 2 WINNER - Best Overall : E05CF367-9EF2-4CDC-B6F3-537E29124A30
  --SESSION 3 WINNER - Best Score : 7F3D5703-EF1E-4C00-96C7-5E60C4D72934
  --SESSION 4 WINNER - 2nd Best Gen Time: 20F29602-B495-481F-9963-7648704CBB45
