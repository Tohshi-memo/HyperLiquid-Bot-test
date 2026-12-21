# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T01:22:35.531683+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.8063` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4718` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0137` n `13`; crypto_alt avg `-0.1896` n `240`; crypto_major avg `-0.2762` n `8`; equity avg `-0.185` n `170`; fx avg `0.0614` n `6`; index avg `-0.0267` n `27`; metal avg `-0.026` n `21`; unknown avg `1.0279` n `1263`
- 1h: commodity avg `-0.0433` n `13`; crypto_alt avg `-0.3938` n `240`; crypto_major avg `-0.7221` n `8`; equity avg `-0.4158` n `170`; fx avg `0.0108` n `6`; index avg `-0.0496` n `27`; metal avg `-0.0281` n `21`; unknown avg `1.8158` n `1267`
- 4h: commodity avg `-0.0664` n `13`; crypto_alt avg `-1.2981` n `240`; crypto_major avg `-1.5313` n `8`; equity avg `-0.4968` n `170`; fx avg `-0.0174` n `6`; index avg `-0.0595` n `27`; metal avg `0.275` n `21`; unknown avg `0.845` n `1213`
- 24h: commodity avg `-0.0986` n `13`; crypto_alt avg `-2.8171` n `240`; crypto_major avg `-1.9474` n `8`; equity avg `-0.7966` n `170`; fx avg `-0.0265` n `6`; index avg `-0.0649` n `27`; metal avg `0.267` n `21`; unknown avg `1.375` n `996`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1116`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0847`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0838`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0777`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0758`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0737`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0717`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0675`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0646`, n `669`, weak_sample_signal
