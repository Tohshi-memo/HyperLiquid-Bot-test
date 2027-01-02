# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T16:37:26.416411+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.65` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.2134` n `240`; crypto_major avg `-0.1055` n `8`; equity avg `-0.0449` n `212`; fx avg `-0.0017` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0288` n `21`; unknown avg `0.0112` n `1558`
- 1h: commodity avg `-0.3414` n `13`; crypto_alt avg `0.6979` n `240`; crypto_major avg `0.8852` n `8`; equity avg `0.1961` n `212`; fx avg `0.0076` n `6`; index avg `0.0273` n `27`; metal avg `0.0112` n `21`; unknown avg `11.9215` n `1516`
- 4h: commodity avg `-0.0907` n `13`; crypto_alt avg `-0.5982` n `240`; crypto_major avg `-0.8169` n `8`; equity avg `-0.4008` n `212`; fx avg `-0.0243` n `6`; index avg `-0.0539` n `27`; metal avg `-0.125` n `21`; unknown avg `2.9629` n `1510`
- 24h: commodity avg `2.827` n `13`; crypto_alt avg `-5.7274` n `240`; crypto_major avg `-5.0331` n `8`; equity avg `-2.4885` n `212`; fx avg `-0.0598` n `6`; index avg `-0.3407` n `27`; metal avg `-0.2957` n `21`; unknown avg `2.5455` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2987`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1946`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1852`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.165`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
