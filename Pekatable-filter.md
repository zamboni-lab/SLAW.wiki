## Peaktable filters

The peaktable filters are a set of operation that you can specify which will be apply on all your peaktable before alignment. This is especially useful if you:
1. Encounter processing issues and your gradient is very long.
2. Only want a very fast processing to pick the main features.
3. Want to discard the beginning or the end of the gradient.
All these filter need to be applied into the __peakpicking/peaktable_filter__ arguments, a filter is composed of 4 elements:

[__METRIC__][__OPERATOR__][__VALUE__]

For example by default to pick the 30000 most intense peaks the filter is `absolute_intensity top 30000`. A command to remove the peak eluting before 2 mins and after 20 would be: `rt greater 2 & rt lower 20` Authorized values for the different elements are:

* METRICS:
  * absolute_intensity: Peak area in absolute value
  * relative_intensity: Peak area in relative value
  * absolute_height: Peak height in absolute value
  * relative_height: Peak height in relative value
  * SN: Signal-to-noise as measured by the peakpicking algorithm used
  * peakwidth: The measured peakwidth.
  * mz: The mass-to-charge
  * rt: The retention time

* OPERATOR:
  * greater: Select features with __METRIC__ greater than __VALUE__.
  * lower: Select features with __METRIC__ lower than __VALUE__.
  * equal: Select features with __METRIC__ equal to __VALUE__.
  * top: Select the __VALUE__ features with the top __METRIC__ values.
  * bottom: Select the __VALUE__ features with the bttom __METRIC__ values.

* VALUE:
Any numeric value, only integer for __top__ or __bottom__ and and float for __greater__ and __lower__.
