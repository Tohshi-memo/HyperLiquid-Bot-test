# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T02:22:45.505757+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0385` n `13`; crypto_alt avg `-0.2643` n `240`; crypto_major avg `-0.3468` n `8`; equity avg `-0.3852` n `168`; fx avg `-0.018` n `6`; index avg `-0.0341` n `27`; metal avg `-0.0495` n `21`; unknown avg `0.1874` n `1265`
- 1h: commodity avg `-0.0602` n `13`; crypto_alt avg `0.3356` n `240`; crypto_major avg `0.088` n `8`; equity avg `0.4862` n `168`; fx avg `-0.0267` n `6`; index avg `0.0677` n `27`; metal avg `0.2625` n `21`; unknown avg `287.6578` n `1255`
- 4h: commodity avg `-0.1164` n `13`; crypto_alt avg `-0.4518` n `240`; crypto_major avg `-0.7327` n `8`; equity avg `0.6925` n `168`; fx avg `-0.1236` n `6`; index avg `0.1072` n `27`; metal avg `0.1577` n `21`; unknown avg `349.4531` n `1177`
- 24h: commodity avg `-0.0312` n `13`; crypto_alt avg `-0.1077` n `240`; crypto_major avg `-1.3423` n `8`; equity avg `1.104` n `168`; fx avg `-0.1502` n `6`; index avg `0.0439` n `27`; metal avg `1.2359` n `21`; unknown avg `232.2731` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0452`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0441`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal
