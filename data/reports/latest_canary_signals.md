# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T17:22:31.577670+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2258` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0683` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.1561` n `240`; crypto_major avg `-0.2503` n `8`; equity avg `0.0187` n `170`; fx avg `-0.0025` n `6`; index avg `0.0026` n `27`; metal avg `-0.034` n `21`; unknown avg `0.1226` n `1281`
- 1h: commodity avg `-0.0082` n `13`; crypto_alt avg `0.4442` n `240`; crypto_major avg `0.0875` n `8`; equity avg `0.6858` n `170`; fx avg `0.0059` n `6`; index avg `0.0603` n `27`; metal avg `-0.0257` n `21`; unknown avg `0.1459` n `1261`
- 4h: commodity avg `0.2111` n `13`; crypto_alt avg `1.7721` n `240`; crypto_major avg `2.2794` n `8`; equity avg `2.0991` n `170`; fx avg `-0.086` n `6`; index avg `0.214` n `27`; metal avg `0.0536` n `21`; unknown avg `30.0546` n `1247`
- 24h: commodity avg `-0.0604` n `13`; crypto_alt avg `-0.44` n `240`; crypto_major avg `-1.4962` n `8`; equity avg `1.0551` n `170`; fx avg `-0.0267` n `6`; index avg `0.1555` n `27`; metal avg `-0.2826` n `21`; unknown avg `279.9144` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
