# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T14:37:22.984881+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.8162` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.7515` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.7362` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.6749` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `2.3899` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.3709` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.37` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `1.5557` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.2253` n `240`; crypto_major avg `-0.5306` n `8`; equity avg `0.0365` n `169`; fx avg `0.0005` n `6`; index avg `0.0046` n `27`; metal avg `-0.0056` n `21`; unknown avg `4.1234` n `1271`
- 1h: commodity avg `0.0257` n `13`; crypto_alt avg `1.9954` n `240`; crypto_major avg `2.4156` n `8`; equity avg `0.8599` n `169`; fx avg `-0.0038` n `6`; index avg `0.0756` n `27`; metal avg `0.0447` n `21`; unknown avg `165.0067` n `1259`
- 4h: commodity avg `-0.0463` n `13`; crypto_alt avg `-2.0767` n `240`; crypto_major avg `-2.7978` n `8`; equity avg `-0.1229` n `169`; fx avg `-0.0151` n `6`; index avg `0.0184` n `27`; metal avg `-0.0616` n `21`; unknown avg `176.9845` n `1219`
- 24h: commodity avg `-0.2044` n `13`; crypto_alt avg `-12.0701` n `240`; crypto_major avg `-12.7197` n `8`; equity avg `-1.7438` n `169`; fx avg `-0.0421` n `6`; index avg `-0.1926` n `27`; metal avg `0.175` n `21`; unknown avg `195.166` n `1073`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
