# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T19:22:30.667227+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6397` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.615` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1189` n `13`; crypto_alt avg `0.6364` n `240`; crypto_major avg `0.5393` n `8`; equity avg `0.3329` n `169`; fx avg `-0.0011` n `6`; index avg `0.0542` n `27`; metal avg `0.0291` n `21`; unknown avg `0.5416` n `1280`
- 1h: commodity avg `0.1331` n `13`; crypto_alt avg `0.3596` n `240`; crypto_major avg `0.053` n `8`; equity avg `-0.1269` n `169`; fx avg `-0.023` n `6`; index avg `0.0057` n `27`; metal avg `-0.0313` n `21`; unknown avg `-0.1119` n `1264`
- 4h: commodity avg `-0.129` n `13`; crypto_alt avg `1.1095` n `240`; crypto_major avg `1.7983` n `8`; equity avg `0.1833` n `169`; fx avg `0.0452` n `6`; index avg `-0.016` n `27`; metal avg `0.1586` n `21`; unknown avg `29.0046` n `1252`
- 24h: commodity avg `-0.4362` n `13`; crypto_alt avg `-1.5626` n `240`; crypto_major avg `-1.1765` n `8`; equity avg `-0.7946` n `169`; fx avg `0.2517` n `6`; index avg `-0.1694` n `27`; metal avg `0.501` n `21`; unknown avg `32.8265` n `1123`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
