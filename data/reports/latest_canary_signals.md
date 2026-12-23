# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T14:52:51.599394+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2197` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0642` n `13`; crypto_alt avg `0.0751` n `240`; crypto_major avg `0.0566` n `8`; equity avg `0.8006` n `188`; fx avg `-0.0191` n `6`; index avg `0.0693` n `27`; metal avg `-0.002` n `21`; unknown avg `1.0505` n `1372`
- 1h: commodity avg `-0.2215` n `13`; crypto_alt avg `-0.2795` n `240`; crypto_major avg `-0.4819` n `8`; equity avg `0.7239` n `188`; fx avg `-0.0216` n `6`; index avg `0.0666` n `27`; metal avg `0.0455` n `21`; unknown avg `0.5523` n `1356`
- 4h: commodity avg `-0.1738` n `13`; crypto_alt avg `-0.5125` n `240`; crypto_major avg `-1.2258` n `8`; equity avg `0.0194` n `188`; fx avg `-0.0367` n `6`; index avg `-0.0061` n `27`; metal avg `-0.1501` n `21`; unknown avg `75.8933` n `1342`
- 24h: commodity avg `-0.8803` n `13`; crypto_alt avg `1.3704` n `240`; crypto_major avg `1.3433` n `8`; equity avg `0.6393` n `188`; fx avg `-0.0981` n `6`; index avg `0.1175` n `27`; metal avg `-0.0865` n `21`; unknown avg `1.9398` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1891`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
