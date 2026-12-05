# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T20:52:21.705115+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.24` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.561` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `-0.3661` n `240`; crypto_major avg `-0.1779` n `8`; equity avg `-0.1618` n `169`; fx avg `0.0006` n `6`; index avg `-0.0151` n `27`; metal avg `0.0012` n `21`; unknown avg `159.1858` n `1271`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `0.7444` n `240`; crypto_major avg `0.6406` n `8`; equity avg `0.0562` n `169`; fx avg `0.0` n `6`; index avg `-0.0019` n `27`; metal avg `0.0158` n `21`; unknown avg `4.882` n `1217`
- 4h: commodity avg `0.0057` n `13`; crypto_alt avg `1.4975` n `240`; crypto_major avg `1.5655` n `8`; equity avg `0.3802` n `169`; fx avg `-0.0038` n `6`; index avg `0.0211` n `27`; metal avg `0.0045` n `21`; unknown avg `66.4301` n `1173`
- 24h: commodity avg `-0.1495` n `13`; crypto_alt avg `-8.8174` n `240`; crypto_major avg `-9.2564` n `8`; equity avg `-1.1848` n `169`; fx avg `-0.0007` n `6`; index avg `-0.1421` n `27`; metal avg `-0.0824` n `21`; unknown avg `247.7381` n `1004`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
