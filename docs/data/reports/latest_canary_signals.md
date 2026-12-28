# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T23:52:26.743385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.27` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0146` n `13`; crypto_alt avg `0.3602` n `240`; crypto_major avg `0.2189` n `8`; equity avg `-0.0421` n `206`; fx avg `0.0077` n `6`; index avg `-0.02` n `27`; metal avg `-0.019` n `21`; unknown avg `0.8393` n `1402`
- 1h: commodity avg `0.0242` n `13`; crypto_alt avg `0.7921` n `240`; crypto_major avg `0.6658` n `8`; equity avg `0.1503` n `206`; fx avg `-0.0182` n `6`; index avg `-0.0032` n `27`; metal avg `0.0806` n `21`; unknown avg `1.7446` n `1376`
- 4h: commodity avg `-0.0398` n `13`; crypto_alt avg `1.4668` n `240`; crypto_major avg `1.0973` n `8`; equity avg `0.3476` n `206`; fx avg `0.0011` n `6`; index avg `0.0074` n `27`; metal avg `0.0668` n `21`; unknown avg `0.5254` n `1176`
- 24h: commodity avg `-0.5248` n `13`; crypto_alt avg `-0.7236` n `240`; crypto_major avg `-0.4962` n `8`; equity avg `-0.5315` n `206`; fx avg `0.0696` n `6`; index avg `0.0158` n `27`; metal avg `-0.1952` n `21`; unknown avg `7.8213` n `931`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1355`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
