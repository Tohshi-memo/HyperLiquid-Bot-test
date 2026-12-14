# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T21:22:31.989889+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0136` n `13`; crypto_alt avg `0.2329` n `240`; crypto_major avg `0.1236` n `8`; equity avg `0.261` n `169`; fx avg `-0.0055` n `6`; index avg `0.0331` n `27`; metal avg `-0.0115` n `21`; unknown avg `-0.0765` n `1259`
- 1h: commodity avg `-0.0463` n `13`; crypto_alt avg `-0.3772` n `240`; crypto_major avg `-0.5339` n `8`; equity avg `-0.3845` n `169`; fx avg `-0.0057` n `6`; index avg `-0.0335` n `27`; metal avg `-0.0213` n `21`; unknown avg `22.489` n `1231`
- 4h: commodity avg `-0.0859` n `13`; crypto_alt avg `-0.9931` n `240`; crypto_major avg `-0.9652` n `8`; equity avg `-0.3531` n `169`; fx avg `0.0024` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0269` n `21`; unknown avg `81.7348` n `1211`
- 24h: commodity avg `-0.1703` n `13`; crypto_alt avg `-2.2802` n `240`; crypto_major avg `-2.5785` n `8`; equity avg `-1.9934` n `169`; fx avg `-0.1288` n `6`; index avg `-0.1732` n `27`; metal avg `-0.9058` n `21`; unknown avg `0.0625` n `993`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1418`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
