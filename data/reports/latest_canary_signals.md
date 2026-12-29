# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T00:52:40.050012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0157` n `13`; crypto_alt avg `0.0484` n `240`; crypto_major avg `-0.0787` n `8`; equity avg `-0.0203` n `206`; fx avg `0.0002` n `6`; index avg `-0.0036` n `27`; metal avg `0.0248` n `21`; unknown avg `0.7146` n `1400`
- 1h: commodity avg `-0.0604` n `13`; crypto_alt avg `-0.2747` n `240`; crypto_major avg `-0.2262` n `8`; equity avg `0.076` n `206`; fx avg `-0.0146` n `6`; index avg `0.0186` n `27`; metal avg `0.0583` n `21`; unknown avg `0.2839` n `1360`
- 4h: commodity avg `-0.165` n `13`; crypto_alt avg `0.9793` n `240`; crypto_major avg `0.7856` n `8`; equity avg `0.2747` n `206`; fx avg `-0.0256` n `6`; index avg `0.0137` n `27`; metal avg `0.1184` n `21`; unknown avg `-0.0242` n `1176`
- 24h: commodity avg `-0.4423` n `13`; crypto_alt avg `-0.6193` n `240`; crypto_major avg `-0.4826` n `8`; equity avg `-0.291` n `206`; fx avg `0.0061` n `6`; index avg `0.042` n `27`; metal avg `-0.1148` n `21`; unknown avg `6.8975` n `931`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1303`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
