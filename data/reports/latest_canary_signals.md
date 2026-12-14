# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T12:07:29.344935+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0104` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1215` n `13`; crypto_alt avg `-0.2806` n `240`; crypto_major avg `-0.2939` n `8`; equity avg `-0.2012` n `169`; fx avg `0.0002` n `6`; index avg `-0.0319` n `27`; metal avg `-0.0111` n `21`; unknown avg `0.1402` n `1251`
- 1h: commodity avg `-0.2002` n `13`; crypto_alt avg `-0.6396` n `240`; crypto_major avg `-0.3412` n `8`; equity avg `-0.26` n `169`; fx avg `-0.0404` n `6`; index avg `-0.0166` n `27`; metal avg `0.0875` n `21`; unknown avg `0.0887` n `1251`
- 4h: commodity avg `-0.0832` n `13`; crypto_alt avg `-0.8957` n `240`; crypto_major avg `-1.0994` n `8`; equity avg `-0.6046` n `169`; fx avg `0.0261` n `6`; index avg `-0.089` n `27`; metal avg `-0.0954` n `21`; unknown avg `377.1088` n `1069`
- 24h: commodity avg `0.0468` n `13`; crypto_alt avg `-0.5903` n `240`; crypto_major avg `-0.6736` n `8`; equity avg `-0.7408` n `169`; fx avg `-0.0188` n `6`; index avg `-0.0627` n `27`; metal avg `-0.5278` n `21`; unknown avg `-0.0362` n `1016`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.167`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
