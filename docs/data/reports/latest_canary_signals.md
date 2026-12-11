# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T08:07:26.095942+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0881` n `13`; crypto_alt avg `0.0777` n `240`; crypto_major avg `0.1914` n `8`; equity avg `-0.1058` n `169`; fx avg `-0.0098` n `6`; index avg `-0.0132` n `27`; metal avg `0.0476` n `21`; unknown avg `32.3851` n `1236`
- 1h: commodity avg `-0.1585` n `13`; crypto_alt avg `-0.4852` n `240`; crypto_major avg `-0.7104` n `8`; equity avg `-0.3402` n `169`; fx avg `0.0357` n `6`; index avg `-0.0429` n `27`; metal avg `0.2388` n `21`; unknown avg `447.8724` n `1138`
- 4h: commodity avg `-0.4733` n `13`; crypto_alt avg `-0.8116` n `240`; crypto_major avg `-0.9648` n `8`; equity avg `-0.2993` n `169`; fx avg `0.0011` n `6`; index avg `-0.0827` n `27`; metal avg `0.4404` n `21`; unknown avg `234.7407` n `1096`
- 24h: commodity avg `-0.4244` n `13`; crypto_alt avg `-3.8559` n `240`; crypto_major avg `-4.0032` n `8`; equity avg `-4.3306` n `169`; fx avg `-0.0999` n `6`; index avg `-0.6173` n `27`; metal avg `-0.7655` n `21`; unknown avg `1.899` n `1018`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1373`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
