# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T12:07:23.835092+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0025` n `13`; crypto_alt avg `0.3395` n `239`; crypto_major avg `0.1186` n `8`; equity avg `0.2276` n `168`; fx avg `-0.0006` n `6`; index avg `0.0382` n `27`; metal avg `0.0121` n `20`; unknown avg `-0.1899` n `1246`
- 1h: commodity avg `0.0059` n `13`; crypto_alt avg `0.861` n `239`; crypto_major avg `0.8166` n `8`; equity avg `0.5624` n `168`; fx avg `-0.0034` n `6`; index avg `0.0676` n `27`; metal avg `0.0508` n `20`; unknown avg `32.2481` n `1252`
- 4h: commodity avg `-0.008` n `13`; crypto_alt avg `-0.2917` n `239`; crypto_major avg `-0.3949` n `8`; equity avg `0.0964` n `168`; fx avg `-0.0171` n `6`; index avg `0.0222` n `27`; metal avg `-0.0371` n `20`; unknown avg `266.7146` n `1166`
- 24h: commodity avg `0.0991` n `13`; crypto_alt avg `-2.1158` n `239`; crypto_major avg `-0.6561` n `8`; equity avg `0.7169` n `168`; fx avg `-0.0067` n `6`; index avg `0.1104` n `27`; metal avg `-0.0484` n `20`; unknown avg `46.6783` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
