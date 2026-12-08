# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T21:37:30.769846+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.29` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0194` n `13`; crypto_alt avg `-0.1148` n `240`; crypto_major avg `-0.1962` n `8`; equity avg `-0.0852` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0061` n `27`; metal avg `0.0001` n `21`; unknown avg `-0.0553` n `1266`
- 1h: commodity avg `0.0024` n `13`; crypto_alt avg `-0.2055` n `240`; crypto_major avg `-0.3618` n `8`; equity avg `-0.2603` n `169`; fx avg `-0.0095` n `6`; index avg `-0.0331` n `27`; metal avg `-0.0647` n `21`; unknown avg `43.0976` n `1219`
- 4h: commodity avg `0.0315` n `13`; crypto_alt avg `0.0561` n `240`; crypto_major avg `0.61` n `8`; equity avg `0.2993` n `169`; fx avg `0.0029` n `6`; index avg `0.0481` n `27`; metal avg `-0.0308` n `21`; unknown avg `15.2605` n `1207`
- 24h: commodity avg `0.2406` n `13`; crypto_alt avg `0.3579` n `240`; crypto_major avg `0.1053` n `8`; equity avg `0.7174` n `169`; fx avg `0.132` n `6`; index avg `0.1528` n `27`; metal avg `-0.2488` n `21`; unknown avg `2.9054` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
