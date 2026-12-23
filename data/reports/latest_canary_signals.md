# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T09:07:41.203433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0468` n `13`; crypto_alt avg `0.1026` n `240`; crypto_major avg `-0.0123` n `8`; equity avg `0.0225` n `188`; fx avg `0.0258` n `6`; index avg `0.0101` n `27`; metal avg `0.034` n `21`; unknown avg `0.212` n `1358`
- 1h: commodity avg `-0.0601` n `13`; crypto_alt avg `0.2021` n `240`; crypto_major avg `-0.0676` n `8`; equity avg `-0.1412` n `188`; fx avg `0.0462` n `6`; index avg `0.0059` n `27`; metal avg `0.0855` n `21`; unknown avg `0.6919` n `1346`
- 4h: commodity avg `-0.3991` n `13`; crypto_alt avg `0.5534` n `240`; crypto_major avg `0.4359` n `8`; equity avg `0.3183` n `188`; fx avg `0.0754` n `6`; index avg `0.0549` n `27`; metal avg `0.2945` n `21`; unknown avg `2.406` n `1276`
- 24h: commodity avg `-0.2736` n `13`; crypto_alt avg `1.4421` n `240`; crypto_major avg `2.6351` n `8`; equity avg `-0.4692` n `188`; fx avg `-0.0031` n `6`; index avg `0.0537` n `27`; metal avg `0.0686` n `21`; unknown avg `3.0082` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1604`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
