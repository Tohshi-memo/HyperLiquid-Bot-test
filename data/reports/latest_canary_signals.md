# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T00:52:29.487851+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `-0.1776` n `240`; crypto_major avg `-0.1171` n `8`; equity avg `0.0641` n `169`; fx avg `-0.0023` n `6`; index avg `0.005` n `27`; metal avg `0.0344` n `21`; unknown avg `-0.0593` n `1277`
- 1h: commodity avg `-0.019` n `13`; crypto_alt avg `-0.3469` n `240`; crypto_major avg `0.165` n `8`; equity avg `0.1083` n `169`; fx avg `0.0246` n `6`; index avg `0.0095` n `27`; metal avg `0.0497` n `21`; unknown avg `0.1262` n `1251`
- 4h: commodity avg `-0.0971` n `13`; crypto_alt avg `0.3565` n `240`; crypto_major avg `0.9831` n `8`; equity avg `0.4825` n `169`; fx avg `-0.0247` n `6`; index avg `0.0278` n `27`; metal avg `0.1468` n `21`; unknown avg `0.5352` n `1167`
- 24h: commodity avg `-1.23` n `13`; crypto_alt avg `0.3674` n `240`; crypto_major avg `-0.532` n `8`; equity avg `1.5462` n `169`; fx avg `-0.0837` n `6`; index avg `0.1275` n `27`; metal avg `0.4049` n `21`; unknown avg `215.0697` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
