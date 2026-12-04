# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T06:22:46.015576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.9735` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1138` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `0.2475` n `240`; crypto_major avg `0.4331` n `8`; equity avg `-0.0874` n `169`; fx avg `-0.0049` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0082` n `21`; unknown avg `118.7678` n `1265`
- 1h: commodity avg `0.0718` n `13`; crypto_alt avg `-0.3824` n `240`; crypto_major avg `-0.038` n `8`; equity avg `-0.1356` n `169`; fx avg `0.0064` n `6`; index avg `-0.0474` n `27`; metal avg `-0.1924` n `21`; unknown avg `16.8928` n `1237`
- 4h: commodity avg `-0.1579` n `13`; crypto_alt avg `-1.0419` n `240`; crypto_major avg `-1.5312` n `8`; equity avg `-3.5047` n `169`; fx avg `-0.0147` n `6`; index avg `-0.4174` n `27`; metal avg `-0.8017` n `21`; unknown avg `4.7631` n `1223`
- 24h: commodity avg `-0.4421` n `13`; crypto_alt avg `-1.8479` n `240`; crypto_major avg `-3.2037` n `8`; equity avg `-2.1877` n `169`; fx avg `-0.0792` n `6`; index avg `-0.3666` n `27`; metal avg `-0.758` n `21`; unknown avg `417.6382` n `1010`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
