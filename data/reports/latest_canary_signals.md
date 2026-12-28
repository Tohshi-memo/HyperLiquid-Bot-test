# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T00:22:28.277367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.3374` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0154` n `13`; crypto_alt avg `0.1216` n `240`; crypto_major avg `0.274` n `8`; equity avg `-0.0234` n `206`; fx avg `0.0117` n `6`; index avg `-0.0116` n `27`; metal avg `0.0873` n `21`; unknown avg `1.9853` n `1371`
- 1h: commodity avg `-0.1276` n `13`; crypto_alt avg `0.0872` n `240`; crypto_major avg `0.318` n `8`; equity avg `-0.1901` n `206`; fx avg `0.0511` n `6`; index avg `-0.0411` n `27`; metal avg `-0.0783` n `21`; unknown avg `-0.362` n `1329`
- 4h: commodity avg `-0.4651` n `13`; crypto_alt avg `-1.5038` n `240`; crypto_major avg `-1.4038` n `8`; equity avg `-0.3704` n `206`; fx avg `0.0381` n `6`; index avg `-0.0664` n `27`; metal avg `-0.2658` n `21`; unknown avg `2.6299` n `1201`
- 24h: commodity avg `-0.5106` n `13`; crypto_alt avg `-1.3011` n `240`; crypto_major avg `-0.6676` n `8`; equity avg `-0.2427` n `206`; fx avg `0.0438` n `6`; index avg `-0.0476` n `27`; metal avg `-0.104` n `21`; unknown avg `171.4908` n `1011`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
